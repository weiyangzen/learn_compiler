# Research: sources/llvm-project/libc/src/__support/wctype/lower_to_upper.h

## Purpose
Provides constexpr Unicode lower-to-upper case mapping tables for wide-character support.

## Important APIs/Data Structures
Defines `wctype_internal::LOWER_TO_UPPER_MAP` as `PerfectHashMap<1151>` and `LOWER_TO_UPPER_MAP_32` as `PerfectHashMap<307>`, populated with code point mapping pairs.

## Control Flow
There is no runtime control flow in this header; consumers query the perfect hash maps to translate code points.

## Dependencies
Depends on `perfect_hash_map.h`.

## Integration Points
Used by wide-character case conversion utilities, likely including `towupper`-style implementations.

## Risks
Correctness depends on table generation accuracy and synchronization with the Unicode version expected by the rest of libc. Large constexpr tables can affect compile time and object size.

## Test/Build Signals
Tests should sample ASCII, Latin extended, Greek, Cyrillic, and supplementary-plane mappings from both tables, plus code points with no uppercase mapping.
