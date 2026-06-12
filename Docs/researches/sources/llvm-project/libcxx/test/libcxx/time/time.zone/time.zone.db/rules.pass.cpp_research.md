# Research: sources/llvm-project/libcxx/test/libcxx/time/time.zone/time.zone.db/rules.pass.cpp

## Purpose
Exercises libc++'s private parser for IANA `Rule` records across names, year ranges, months, day selectors, time fields, save offsets, letters, and ordering.

## Important APIs/Data Structures
Private headers `tzdb/types_private.h` and `tzdb/tzdb_private.h`, `std::chrono::__init_tzdb`, `__rules_storage_type`, and public chrono calendar/duration types.

## Control Flow
`parse_result` writes fake tzdata and initializes a private rules store. Invalid grammar cases expect precise exceptions. Valid sections check grouped rule names, min/max/only year parsing, shortest month abbreviations, day constraints, at-time clocks, save flags, letters, and mixed ordering.

## Dependencies
Requires private experimental include path, chrono, fstream, variant, filesystem helpers, assertion/concat macros, and `test_tzdb.h`.

## Integration Points
Protects implementation-only tzdb rule parsing used later by `time_zone::get_info` rule selection.

## Risks
Very sensitive to private struct layout, parser diagnostics, and IANA grammar interpretation. It may need updates when private tzdb representation changes.

## Test/Build Signals
C++20/tzdb required plus `ADDITIONAL_COMPILE_FLAGS` for private headers. Passing means rule parsing and validation remain compatible with libc++ internals.
