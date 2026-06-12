# Research: sources/gcc/libstdc++-v3/testsuite/std/format/ranges/format_kind.cc

## Purpose
Verifies `std::format_kind` classification for standard containers, custom ranges, and user overrides across sequence/set/map/string modes.

## Important APIs/Data Structures
- Key APIs: `std::format`, `std::format_kind`, `std::formattable`, `std::range_format`.
- Local helper types/aliases: `MyVec`, `MySet`, `MyMap`, `CustFormat`, `key_type`, `mapped_type`.

## Control Flow
`main()` drives the scenario by calling `test_override()`; those helpers stage custom ranges or values, then validate behavior with `VERIFY` and `static_assert`.

## Dependencies
- Headers: `<deque>`, `<flat_map>`, `<flat_set>`, `<format>`, `<list>`, `<map>`, `<set>`, `<testsuite_hooks.h>`.
- `testsuite_hooks.h` provides the `VERIFY` runtime assertion macro.

## Integration Points
This file integrates with libstdc++ `<format>` support and the testsuite’s `VERIFY`/diagnostic harness to pin parser, formatter, and feature-macro behavior against standard wording and prior bugs.

## Risks
The main risk is silent semantic drift in a narrow standard-library corner case that still compiles cleanly.

## Test/Build Signals
- `dg-do run` in C++23 mode.
- `VERIFY` count: 7; `static_assert` count: 21.
