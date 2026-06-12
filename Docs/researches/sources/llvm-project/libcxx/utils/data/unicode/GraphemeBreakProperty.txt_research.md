# Research: sources/llvm-project/libcxx/utils/data/unicode/GraphemeBreakProperty.txt

## Purpose

This file is the Unicode 16.0.0 `GraphemeBreakProperty` data file used by libc++ Unicode tooling. It assigns Unicode code points and code point ranges to `Grapheme_Cluster_Break` property values, which are the property classes needed by Unicode text segmentation algorithms for extended grapheme clusters.

The file is declarative data, not executable code. Its header identifies the data version (`GraphemeBreakProperty-16.0.0.txt`), generation date (`2024-05-31`), Unicode terms link, and UAX #44 documentation reference. It also states the default rule: code points not explicitly listed have `Grapheme_Cluster_Break=Other`.

## Important APIs and Data Structures

There are no functions, classes, or exported symbols in this source. The effective data structure is a sorted table of range records:

```text
<code point>[..<code point>] ; <Grapheme_Cluster_Break property> # <general category> [count] <name/comment>
```

The explicit property groups and total code point counts are:

| Property | Total code points | Range records |
| --- | ---: | ---: |
| `Prepend` | 28 | 16 |
| `CR` | 1 | 1 |
| `LF` | 1 | 1 |
| `Control` | 3,893 | 26 |
| `Extend` | 2,198 | 412 |
| `Regional_Indicator` | 26 | 1 |
| `SpacingMark` | 378 | 155 |
| `L` | 125 | 2 |
| `V` | 100 | 4 |
| `T` | 137 | 2 |
| `LV` | 399 | 399 |
| `LVT` | 10,773 | 399 |
| `ZWJ` | 1 | 1 |

The table includes singleton entries such as `000D ; CR`, ranges such as `0300..036F ; Extend`, and dense Hangul syllable sections for `LV` and `LVT`. The parser consuming this file must also honor the `# @missing: 0000..10FFFF; Other` directive or equivalent fallback logic.

## Control Flow

As a data file, it has no runtime control flow. The expected consumer flow is:

1. Read metadata and comments while ignoring non-data comment lines.
2. Parse each non-comment data record into a code point or inclusive range plus a property value.
3. Populate a lookup table, compressed interval table, generated source table, or test fixture for grapheme cluster boundary logic.
4. Treat any unlisted code point as `Other`.
5. Use the resulting property lookup as input to Unicode grapheme break rules, especially rules for controls, combining marks, zero-width joiner sequences, regional indicators, and Hangul syllable composition.

The ordering is meaningful for generation and review: property sections are grouped, each group ends with a `# Total code points:` summary, and the file ends after the `ZWJ` section.

## Dependencies

The file depends on the Unicode Character Database format documented by UAX #44 and on the Unicode 16.0.0 definition of `Grapheme_Cluster_Break`. It references Unicode naming, general categories, reserved ranges, and the default `Other` value from the UCD data model.

Likely build-time consumers need a parser that understands:

- Hexadecimal scalar values and inclusive `..` ranges.
- Semicolon-separated property fields.
- `#` comments, including optional general category/count/name annotations.
- `# @missing` default declarations.
- Unicode scalar range limits through `10FFFF`.

## Integration Points

Within libc++ Unicode tooling, this file is expected to feed generation or validation of grapheme segmentation support. It integrates with any table generator, conformance-test generator, or normalization/text-processing utility that needs the `Grapheme_Cluster_Break` class for a code point.

Important integration contracts are the exact property spellings (`Regional_Indicator`, `SpacingMark`, `ZWJ`, Hangul `L`/`V`/`T`/`LV`/`LVT`, etc.), stable UCD range syntax, and the implicit `Other` fallback. Downstream generated code should keep this file aligned with other Unicode 16.0.0 segmentation data, such as grapheme break tests and emoji/extended pictographic data, because grapheme cluster decisions combine multiple Unicode data sources.

## Risks

The main risk is silent Unicode version skew. If this file is updated without updating related generated tables or tests, grapheme segmentation can disagree with Unicode 16.0.0 expectations.

Parser mistakes are also high impact. Dropping `# @missing`, mishandling inclusive range endpoints, treating comments as data, or normalizing property names incorrectly would classify code points incorrectly. The dense Hangul sections are particularly sensitive because `LV` has 399 singleton records while `LVT` has 399 ranges covering 10,773 code points.

Another risk is assuming the annotation after `#` is authoritative input. The semantic fields are the range and property before the comment; the general category, count, and character names are review aids. Consumers should not rely on those annotations unless explicitly designed to validate the file.

## Test and Build Signals

Useful validation signals for this file are structural rather than compile-time:

- The file has 1,503 lines and ends with `# EOF`.
- The parsed property totals should match the section summaries listed above.
- All explicit ranges should be valid Unicode scalar values and should not require the consumer to infer unlisted code points except as `Other`.
- Generated segmentation tables should pass Unicode grapheme break conformance tests for the same Unicode version.
- Tests should include examples for controls (`CR`, `LF`, `Control`), combining marks (`Extend`), zero-width joiner (`ZWJ`), regional indicator pairs, spacing marks, and Hangul `L`/`V`/`T`/`LV`/`LVT` behavior.

