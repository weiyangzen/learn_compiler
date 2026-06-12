# Research: sources/llvm-project/libc/test/src/__support/wctype/wctype_perfect_hash_test.cpp

## Purpose
Validates Unicode case-conversion perfect hash maps for lower-to-upper and upper-to-lower mappings.

## Important APIs/Data Structures
Uses generated maps from `lower_to_upper.h` and `upper_to_lower.h`, large constexpr data arrays `LOWER_TO_UPPER_DATA`, `UPPER_TO_LOWER_DATA`, and optional `_32` arrays when `WINT_MAX > 0xFFFF`.

## Control Flow
Tests first probe selected keys and non-keys with `contains`, then check selected `find(...).value()` conversions. Full-coverage tests iterate every data entry and assert that source keys exist, target values do not appear as keys, and lookups return the expected paired code point.

## Dependencies
Depends on the lower/upper perfect-hash support headers and the unit-test framework. CMake raises constexpr limits for this file.

## Integration Points
Protects the lookup tables used by wide-character case conversion routines.

## Risks
The large constexpr tables can stress compiler limits. Supplementary-plane coverage depends on `wint_t` width. A hash collision or missing key would affect public case conversion.

## Test/Build Signals
Passing signal is full data-array coverage for 16-bit-range maps and, where available, supplementary 32-bit maps.
