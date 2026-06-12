# Research: sources/gcc/libstdc++-v3/testsuite/std/time/time_zone/get_info_sys.cc

## Purpose
This runtime libstdc++ testsuite file targets C++20 timezone and transition metadata APIs. It exercises `time_zone::get_info(sys_time)` around named-rule transitions, fixed-offset jumps, and historical edge cases. Observable behavior is checked with 61 `VERIFY` assertions.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono`, `std::chrono::time_zone`, `std::chrono::sys_info`, `std::chrono::local_info`.
- The file relies mostly on standard-library entities and test harness helpers, with little or no custom local scaffolding.
- Assertion style: 0 `static_assert` check(s), 61 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- Execution enters `main` and then exercises `test_zurich`, `test_iterate`, `test_shanghai` in source order.
- The scenario includes 1 explicit loop construct(s), typically to walk ranges, retry transitions, or stress the API repeatedly.
- Timezone database lookups feed the later assertions, so the file first resolves the relevant zone or database handle before comparing transition metadata.

## Dependencies
- Headers: `<chrono>`, `<testsuite_hooks.h>`.
- DejaGNU/build directives: `{ dg-do run { target c++20 } }`; `{ dg-require-effective-target tzdb }`.

## Integration Points
- Uses the libstdc++ testsuite hook layer, primarily `VERIFY`, for behavioral assertions.
- Hooks into the runtime tzdb loader and zone registry, so host zoneinfo data and ABI configuration materially affect the result.

## Risks
- Timezone data evolves across tzdb releases; tests that pin exact abbreviations, links, offsets, or DST boundaries are intentionally brittle against data drift.

## Test/Build Signals
- Mode: `runtime`.
- Runtime signals: 61 `VERIFY` assertion(s).
- Environment gate: requires timezone database support at test time.
