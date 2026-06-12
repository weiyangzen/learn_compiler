# Research: sources/llvm-project/libcxx/utils/data/unicode/EastAsianWidth.txt

## Purpose

`EastAsianWidth.txt` is the Unicode 16.0.0 East_Asian_Width property data file vendored under libc++'s Unicode data utilities. It classifies Unicode scalar values and ranges using the six East Asian Width property values `A`, `F`, `H`, `N`, `Na`, and `W`. libc++ utility scripts can consume this file to generate or validate width-related Unicode tables used by library facilities that need standards-aligned character property behavior.

The file is a normative contributory Unicode Character Database data file, dated 2024-04-30, and points readers to UAX 11 for property semantics and UAX 44 for Unicode data file conventions. It is not executable source code; its behavioral surface is the stable text format and the defaulting rules described in the header.

## Important APIs/Data Structures

The primary data structure is a line-oriented range table. Non-comment records use two semicolon-separated fields:

- Field 0: a hexadecimal code point such as `0020`, or an inclusive range such as `0000..001F`.
- Field 1: one East_Asian_Width value: `A` for Ambiguous, `F` for Fullwidth, `H` for Halfwidth, `N` for Neutral, `Na` for Narrow, or `W` for Wide.

Trailing comments add General_Category information, code point counts for ranges, and character names. These comments are useful for review and audit but should not be treated as the authoritative parsed property value. The data section contains 2,643 explicit records across 2,686 total lines.

The header also defines implicit data:

- `@missing: 0000..10FFFF; N` says unlisted code points default to `N`.
- Unassigned code points in CJK Unified Ideographs Extension A, CJK Unified Ideographs, and CJK Compatibility Ideographs default to `W`.
- Undesignated code points in Planes 2 and 3 default to `W`.

Those defaults are part of the effective property map and matter as much as explicit records.

## Control Flow

There is no runtime control flow in the file itself. A consumer's expected processing flow is:

1. Read header metadata and defaulting notes, especially `@missing` and CJK/Plane 2/Plane 3 exceptions.
2. Skip blank lines and comments.
3. Parse each record into an inclusive start code point, inclusive end code point, and property value.
4. Apply explicit records first.
5. Apply Unicode default rules for any code points not covered by explicit records.
6. Emit generated lookup tables, run validation, or answer property queries depending on the consuming utility.

The file is ordered by ascending code point, which supports range-compaction and binary-search table generation. Consumers should preserve inclusive range semantics when translating records into generated code.

## Dependencies

This file depends on the Unicode Character Database format and on the Unicode 16.0.0 definitions of the East_Asian_Width property. The comments reference Unicode reports UAX 11 and UAX 44 as the semantic and file-format specifications.

Within this repository subset, the file has no direct imports or includes. Its practical dependencies are external generator or verifier scripts in libc++'s Unicode utility area that know how to parse Unicode property files. Because the file is data, build dependencies are indirect: generated source or test fixtures may change when this table is refreshed.

## Integration Points

The likely integration point is libc++ Unicode data generation. Scripts can use the file to build compressed property tables for character width classification, conformance checks, or tests around text formatting behavior. The file sits under `libcxx/utils/data/unicode`, so it is best treated as an upstream snapshot rather than hand-maintained project logic.

Downstream integration should honor both explicit records and header default rules. In particular, CJK ideograph ranges and supplementary ideographic planes include wide defaults that are not represented solely by the `@missing` line. Consumers that only parse explicit rows and apply global `N` for everything else will misclassify reserved CJK and Plane 2/3 code points.

## Risks

The main risk is parser drift from the Unicode data contract. A parser that splits on whitespace instead of semicolons, treats comments as data, fails to support ranges, or ignores default rules can silently produce incorrect width tables.

Another risk is Unicode-version skew. The file is explicitly versioned as 16.0.0; combining it with generated artifacts, tests, or companion Unicode data files from another version can create subtle mismatches. Refreshes from Unicode upstream may alter ranges, comments, and reserved-code-point handling, so generated outputs should be rebuilt and reviewed together.

Ambiguous-width code points are also policy-sensitive. The file records `A` as the Unicode property value, but display width in terminals or formatting code may depend on locale or implementation policy. Consumers should not collapse `A` to narrow or wide unless that policy decision is made outside this data file.

## Test/Build Signals

Useful validation signals include successfully parsing all 2,643 data records, recognizing exactly the six property values, and confirming that explicit ranges remain sorted and non-overlapping. A generator should also test representative default-only code points, especially unassigned CJK ranges and Plane 2/3 reserved ranges that default to `W`.

Build signals are indirect: any generated libc++ Unicode tables or tests that depend on East Asian Width data should be regenerated from this file and compared against expected artifacts. Conformance checks should include narrow ASCII (`Na`), fullwidth forms (`F`), halfwidth forms (`H`), emoji and CJK wide ranges (`W`), neutral controls/symbols (`N`), and ambiguous characters (`A`).
