# Research: sources/gcc/libstdc++-v3/testsuite/std/time/zoned_time/requirements.cc

## Purpose
This compile-only libstdc++ testsuite file targets `std::chrono::zoned_time`. The assertions concentrate on basic special member properties, duration normalization, comparison return types, and trait-based constructor availability. The coverage is driven mainly by 12 compile-time assertions rather than runtime execution.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono::zoned_time`, `std::is_default_constructible_v`, `std::chrono`, `std::is_copy_constructible_v`, `std::is_copy_assignable_v`, `std::is_move_constructible_v`.
- The file relies mostly on standard-library entities and test harness helpers, with little or no custom local scaffolding.
- Assertion style: 12 `static_assert` check(s), 0 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- There is no meaningful runtime path; the compiler is the test harness for this file.
- The translation unit forces instantiation and constraint checking through 12 `static_assert` statements, `using` declarations, or explicit template instantiations.

## Dependencies
- Headers: `<chrono>`.
- DejaGNU/build directives: `{ dg-do compile { target c++20 } }`; `{ dg-require-effective-target cxx11_abi }`.

## Integration Points
- Hooks into the runtime tzdb loader and zone registry, so host zoneinfo data and ABI configuration materially affect the result.

## Risks
- Timezone data evolves across tzdb releases; tests that pin exact abbreviations, links, offsets, or DST boundaries are intentionally brittle against data drift.

## Test/Build Signals
- Mode: `compile-only`.
- Compile-time signals: 12 `static_assert` check(s).
