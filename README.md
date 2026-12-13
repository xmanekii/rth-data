# Structured Remembering Traditional Hanzi Data

`rth.json` is a structured dataset based on both volumes of *Remembering Traditional Hanzi* (RTH) by James W. Heisig and Timothy W. Richardson. It is intended for developers building study tools, flashcards, character browsers and other applications for learners following the books.

Rather than providing only a table of characters and their associated keywords, this project also records the mnemonic components used to remember each character, including the particular written form and meaning of each component.

The dataset is distributed as a single UTF-8 JSON file, including the vector graphics needed to represent primitives that cannot reliably be displayed using ordinary fonts.

My webapp using the dataset is available at [manekii.net/rth](https://manekii.net/rth/), with interfaces for browsing characters, studying lessons and testing recall.

## Features

- **Both books:** numbered characters, standalone primitives, and character redefinitions, in their original lesson order.
- **Mnemonic components:** ordered lists of the components used to remember characters in RTH. Each component references a specific written form and the meaning invoked in that mnemonic. Repeated components are preserved.
- **Multiple meanings:** a character may have a keyword as well as several meanings when used as a primitive. Grammatical roles are included where recorded in the books.
- **Alternative written forms:** characters, primitive forms and variants are associated with the same element where appropriate. Each form specifies which of the element's meanings apply to it.
- **Non-Unicode and uncommon glyphs:** embedded SVG graphics represent forms without a suitable or reliably supported Unicode representation, or where the precise form used in RTH is important.
- **Redefinitions:** later keywords for existing elements are represented as separate entries rather than overwriting earlier keywords. Later introductions of meanings are also recorded.

The components recorded here are **mnemonic components**, not necessarily graphical decompositions of Chinese characters. The aim is to represent the way characters are remembered in RTH, rather than to provide a general Chinese dictionary. The books' full mnemonic stories are not reproduced.

## Dataset coverage

| Item | Count |
| --- | ---: |
| Elements | 3,269 |
| Entries | 3,278 |
| Numbered character entries | 3,036 |
| Standalone primitive entries | 233 |
| Redefinition entries | 9 |
| Written forms | 3,349 |
| Mnemonic component occurrences | 6,921 |
| Embedded SVG forms | 94 |

## JSON structure

The root object contains `metadata`, describing the dataset, and `elements`, an array of element records. The metadata includes the title, schema version, language and character set.

The data model distinguishes three concepts:

- An **element** groups related written forms, meanings and appearances in the books.
- An **entry** represents an appearance of that element at a particular point in RTH.
- A **form** represents a particular written shape of the element.

For example, the following is the element for 二 (two):

```json
{
  "id": 2,
  "entries": [
    {
      "id": 2,
      "type": "character",
      "book": 1,
      "lesson": 1,
      "frame": 2,
      "order": 20,
      "keyword": "two"
    }
  ],
  "meanings": [
    { "text": "two" }
  ],
  "forms": [
    {
      "id": 2,
      "type": "character",
      "unicode": "二",
      "meanings": [
        { "text": "two" }
      ],
      "mnemonic_components": [
        { "form": 1, "meaning": "one" },
        { "form": 1, "meaning": "one" }
      ]
    }
  ]
}
```

The two component records refer to the written form with ID `1` (一), using its meaning `one` on both occasions. They are two separate occurrences, not duplicate records to be removed.

Element, entry and form IDs are integers, unique within their respective namespaces. Although some IDs coincide with frame numbers, this is not a general rule. Treat IDs as opaque identifiers, and do not use a Unicode glyph or keyword as a unique key.

### Elements

| Field | Description |
| --- | --- |
| `id` | Unique element ID. |
| `entries` | Appearances of this element in the books. |
| `meanings` | All recorded meanings associated with the element. |
| `forms` | Written forms of the element, with the primary form first. |

An element may have multiple entries, for example when its keyword is redefined in Book 2. It may also have multiple forms, even when it appears only once in the books.

### Entries

| Field | Description |
| --- | --- |
| `id` | Unique entry ID. |
| `type` | `character`, `primitive`, `redefinition` or `supplement`. |
| `book` | Book number (1 or 2). |
| `lesson` | Lesson number within the book. |
| `order` | Ordering value within the lesson; not necessarily consecutive. |
| `frame` | RTH frame number, present for numbered character entries. |
| `keyword` | The keyword for this entry, referring to a meaning of its element. |
| `redefines` | Earlier entry ID of the same element, present for redefinitions. |

The order of study is reconstructed by collecting entries across all elements and sorting by `(book, lesson, order)`. Sorting by frame or ID alone would not correctly position unnumbered primitives and redefinitions.

Each entry uses the primary form of its element (`forms[0]`). For applications storing individual learning progress or personal mnemonics, entry IDs allow redefinitions to be treated separately.

### Meanings

An element's `meanings` array contains objects with the following fields:

| Field | Description |
| --- | --- |
| `text` | Meaning, unique within the element. |
| `grammatical_roles` | Optional array of grammatical roles, such as `noun`, `verb` or `adjective`. |
| `introduced_at` | Optional entry ID identifying a later introduction of this meaning. If absent, introduction at the element's first entry is implied. |

Meanings are not limited to entry keywords. For example, 月 has the keyword `month` and also has the meanings `moon`, `flesh` and `part of the body`.

Meanings that are never invoked by another recorded mnemonic are retained; a learner may still wish to use them in their own mnemonics.

### Written forms

| Field | Description |
| --- | --- |
| `id` | Unique form ID, used by component references. |
| `type` | `character` (primary form, including primary forms of standalone primitives), `primitive` (alternative primitive form) or `variant`. |
| `unicode` | Unicode string representing the glyph, if supplied. |
| `svg` | Complete SVG document as a string, if supplied. |
| `meanings` | Meanings applicable to this particular form. |
| `mnemonic_components` | Ordered component references, if recorded (see below). |
| `mnemonic_status` | Optional explicit status for deliberately omitted components. |

Exactly one of `unicode` and `svg` is present per form. To display an SVG form, render the SVG string as an image rather than displaying the markup as text.

### Mnemonic components

Each component record contains:

| Field | Description |
| --- | --- |
| `form` | ID of the referenced written form (not the element ID or frame number). |
| `meaning` | Meaning invoked in this occurrence, matching a meaning applicable to that form. |

The array is ordered according to the recorded mnemonic component sequence. Preserve this order and repeated references. A component can itself have components, making recursive exploration possible; use a cycle guard if recursively expanding the graph, as self-references can occur.

The following representations have distinct meanings:

| Representation | Interpretation |
| --- | --- |
| Non-empty `mnemonic_components` array | A recorded component list. |
| `"mnemonic_components": []` | An atomic form in this mnemonic model. |
| `"mnemonic_components": null` | A component list was not provided. |
| `"mnemonic_status": "omitted"` | The mnemonic decomposition was deliberately omitted. |
| Neither field is present | No mnemonic record exists for this form in the source dataset. |

In particular, a missing component list should not be interpreted as evidence that a character is atomic.

## Using the dataset

Download `rth.json` and place it alongside your program. The following Python example uses only the standard library. It builds indexes for entries, forms and frames, then resolves the components of a numbered character.

```python
import json
from pathlib import Path

rth = json.loads(Path("rth.json").read_text(encoding="utf-8"))
elements = rth["elements"]

entries = {
    entry["id"]: (element, entry)
    for element in elements
    for entry in element["entries"]
}
forms = {
    form["id"]: form
    for element in elements
    for form in element["forms"]
}
frames = {
    entry["frame"]: (element, entry)
    for element, entry in entries.values()
    if "frame" in entry
}

element, entry = frames[2]
primary = element["forms"][0]
print(primary.get("unicode", "[SVG]"), entry["keyword"])

for component in primary.get("mnemonic_components") or []:
    form = forms[component["form"]]
    print(form.get("unicode", "[SVG]"), component["meaning"])
```

Output:

```text
二 two
一 one
一 one
```

`[SVG]` is only a placeholder for terminal output; applications should display the embedded vector graphic. This minimal example also skips empty or unavailable component lists; a full application should distinguish the states documented above.

### Retrieving a lesson

Using the `entries` index from the preceding example:

```python
ordered = sorted(
    entries.values(),
    key=lambda pair: (
        pair[1]["book"], pair[1]["lesson"], pair[1]["order"]
    ),
)

for element, entry in ordered:
    if entry["book"] == 1 and entry["lesson"] == 3:
        form = element["forms"][0]
        print(form.get("unicode", "[SVG]"), entry["keyword"])
```

This includes all entry types in the lesson. Filter by `entry["type"]` if you only want numbered character entries or wish to exclude standalone primitives.

### Using the dataset in a web application

Serve the JSON alongside your application and load it with `fetch()`:

```javascript
const response = await fetch("./rth.json");
if (!response.ok) throw new Error(`HTTP ${response.status}`);
const { elements } = await response.json();

const forms = new Map(
    elements.flatMap(element =>
        element.forms.map(form => [form.id, form])
    )
);

function glyphImage(form) {
    if ("unicode" in form) {
        const span = document.createElement("span");
        span.lang = "zh-Hant";
        span.textContent = form.unicode;
        return span;
    }

    const img = document.createElement("img");
    img.src = "data:image/svg+xml;charset=utf-8," +
        encodeURIComponent(form.svg);
    img.alt = form.meanings.map(meaning => meaning.text).join(", ");
    return img;
}

// Display the form of a referenced component.
document.body.append(glyphImage(forms.get(1)));
```

Run this in an asynchronous context (such as a JavaScript module). Use a Traditional Chinese font stack for Unicode glyphs. SVGs can be rendered using ordinary image elements without requiring separate image downloads.

## Corrections

If you encounter an incorrect keyword, written form, mnemonic component or other discrepancy with RTH, please open an issue identifying the book, lesson and frame (where applicable), along with the expected correction. Element and form IDs are also useful when reporting errors involving primitives or alternative forms.

## Sources and attribution

The mnemonic data is based on *Remembering Traditional Hanzi*, Books 1 and 2, by James W. Heisig and Timothy W. Richardson.

The SVG glyphs are derived from [AnimCJK](https://github.com/parsimonhi/animCJK), which in turn draws on [Make Me a Hanzi](https://github.com/skishore/makemeahanzi) and Arphic fonts. Selected outlines have been extracted and normalised for this dataset.
