# Research: sources/gcc/libstdc++-v3/testsuite/std/time/zoned_time/deduction.cc

## Purpose
This compile-only libstdc++ testsuite file targets `std::chrono::zoned_time`. The coverage is driven mainly by 17 compile-time assertions rather than runtime execution.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono`, `std::chrono::zoned_time`, `std::chrono::zoned_traits`, `std::chrono::locate_zone`, `std::string_view`.
- Local scaffolding includes `local_tz`, `std`.
- Assertion style: 17 `static_assert` check(s), 0 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- There is no meaningful runtime path; the compiler is the test harness for this file.
- The translation unit forces instantiation and constraint checking through 17 `static_assert` statements, `using` declarations, or explicit template instantiations.

## Dependencies
- Headers: `<chrono>`.
- DejaGNU/build directives: `{ dg-do compile { target c++20 } }`; `{ dg-require-effective-target cxx11_abi }`.

## Integration Points
- Hooks into the runtime tzdb loader and zone registry, so host zoneinfo data and ABI configuration materially affect the result.

## Risks
- Timezone data evolves across tzdb releases; tests that pin exact abbreviations, links, offsets, or DST boundaries are intentionally brittle against data drift.

## Test/Build Signals
- Mode: `compile-only`.
- Compile-time signals: 17 `static_assert` check(s).
