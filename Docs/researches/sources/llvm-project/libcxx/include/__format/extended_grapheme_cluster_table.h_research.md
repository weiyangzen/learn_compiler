# Research: sources/llvm-project/libcxx/include/__format/extended_grapheme_cluster_table.h

## Purpose
This generated header stores Unicode extended grapheme cluster boundary properties for libc++ format width and string-processing algorithms. It maps valid code points to grapheme-break properties used to avoid splitting user-visible characters incorrectly.

## Important APIs/Data Structures
- `std::__extended_grapheme_custer_property_boundary::__property` enumerates generated properties such as `__CR`, `__Extend`, `__Extended_Pictographic`, `__Regional_Indicator`, `__ZWJ`, plus synthetic `__sot`, `__eot`, and `__none` values.
- `__entries` is a sorted packed table of 1501 `uint32_t` ranges.
- `__get_property(char32_t)` returns the property for a code point or `__none` when no stored range matches.
- Each entry stores property bits `[0, 3]`, range size bits `[4, 10]`, and lower-bound code point bits `[11, 31]`.

## Control Flow
`__get_property` constructs an upper-bound search key by shifting the code point and setting the size/property bits. It runs `std::upper_bound`, moves to the previous entry, rebuilds that entry's upper bound from lower bound plus size, and returns the encoded property only if the code point is within range. Otherwise it returns `__none`.

## Dependencies
The header depends on libc++ configuration, `upper_bound`, iterator access, `ptrdiff_t`, and `uint32_t`. Its data is generated from Unicode `GraphemeBreakProperty.txt` and emoji data, including extended pictographic ranges.

## Integration Points
Format string width estimation and escaped-string formatting can use this table through Unicode helpers to segment extended grapheme clusters. It is part of the internal Unicode support layer behind string formatter precision, padding, and debug escaping.

## Risks
The namespace name contains the existing `custer` spelling, so consumers must match that internal ABI spelling. Large Unicode table updates can alter formatting width behavior. The packed range format allows only 7 size bits, so the generator must split larger ranges correctly. Callers are expected to pass valid code points; invalid decoding should be handled before table lookup.

## Test/Build Signals
Build coverage requires C++20 format internals with Unicode enabled. Tests should cover combining marks, regional-indicator flags, Hangul syllable classes, ZWJ emoji sequences, start/end sentinels in higher-level algorithms, and generated-table ordering after regeneration.
