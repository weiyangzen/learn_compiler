# Research: sources/llvm-project/libcxx/utils/data/unicode/emoji-data.txt

## Purpose

This file is the Unicode emoji property data used by libc++ Unicode table generation. Its header identifies it as `emoji-data.txt` dated `2024-05-01`, for Emoji Version 16.0 and later minor revisions, with UTS #51 as the governing specification. The file assigns code points and code point ranges to emoji-related binary properties such as `Emoji`, `Emoji_Presentation`, and `Extended_Pictographic`.

For libc++, the most direct consumer in this work item is `generate_extended_grapheme_cluster_table.py`, which reads this file and folds only the `Extended_Pictographic` ranges into the generated extended grapheme cluster property table used by `<format>` Unicode handling.

## Important APIs and Data Structures

There are no functions or classes because this is declarative Unicode data. The effective record structure is:

```text
<code point>[..<code point>] ; <property> # <emoji version> [count] <sample/name>
```

The file contains these property groups:

| Property | Role |
| --- | --- |
| `Emoji` | Code points considered emoji characters. |
| `Emoji_Presentation` | Code points with default emoji-style presentation. |
| `Emoji_Modifier` | Skin tone modifier characters. |
| `Emoji_Modifier_Base` | Characters that can take emoji modifiers. |
| `Emoji_Component` | Characters used as components in emoji sequences. |
| `Extended_Pictographic` | Pictographic characters used by Unicode grapheme cluster rules, especially ZWJ sequences. |

The header states that omitted code points have `Emoji=No`. The file ends with `# Total elements: 3537` and `#EOF`. Consumers should treat the range/property fields before `#` as authoritative; comments and samples are documentation aids.

## Control Flow

As data, this file has no runtime control flow. A consumer typically:

1. Opens the file as UTF-8 text.
2. Ignores blank lines and comments.
3. Parses hexadecimal singleton or inclusive range syntax.
4. Extracts the property token after the semicolon.
5. Filters to the property or properties it needs.
6. Emits or updates a generated lookup table.

In this subset, `generate_extended_grapheme_cluster_table.py` parses all data records with `parsePropertyLine`, compacts adjacent same-property ranges, then appends only ranges whose property is `Extended_Pictographic` to the grapheme break property ranges before generating C++ table entries.

## Dependencies

This file depends on the Unicode emoji data format from UTS #51 and on the Unicode terms linked in the header. The syntax also follows the broader UCD convention of hexadecimal scalar ranges separated from property names by semicolons.

Local consumers depend on the file living at `sources/llvm-project/libcxx/utils/data/unicode/emoji-data.txt`. The generator regex in `generate_extended_grapheme_cluster_table.py` expects code point fields with four or five uppercase hex digits and a word-like property name.

## Integration Points

The important integration point is with extended grapheme cluster segmentation support. `Extended_Pictographic` participates in Unicode grapheme break rules for emoji ZWJ sequences, so stale or malformed data here can change which formatted strings are treated as one displayed cluster.

This file should remain version-aligned with neighboring Unicode data files consumed by the same generation scripts, especially `GraphemeBreakProperty.txt` and `GraphemeBreakTest.txt`. A Unicode version update is not just a data replacement; generated libc++ headers and tests must be regenerated together.

## Risks

The main risk is Unicode version skew between this file, generated tables, and grapheme break tests. Because `Extended_Pictographic` includes large reserved ranges, a small-looking data update can affect future emoji behavior and table size.

Parser assumptions are another risk. The header warns that whitespace and comments are not guaranteed to have stable structure, so consumers should parse only the formal fields. Any consumer that relies on comment text, sample glyphs, or exact spacing is fragile.

The table includes reserved code point ranges in `Extended_Pictographic`; filtering those out as "not real emoji" would be incorrect for the grapheme cluster property use case.

## Test/Build Signals

Useful validation signals are structural and generated-code based:

- The file should parse without unrecognized data records.
- The last summary should remain consistent with the parsed data.
- `generate_extended_grapheme_cluster_table.py` should regenerate the libc++ grapheme property table without assertion failures.
- The generated table should pass extended grapheme cluster tests generated from `GraphemeBreakTest.txt`.
- Review should confirm that Unicode data files used together are from compatible Unicode/Emoji releases.
