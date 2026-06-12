# Research: sources/gcc/libstdc++-v3/testsuite/std/time/time_zone/get_info_local.cc

## Purpose
This runtime libstdc++ testsuite file targets C++20 timezone and transition metadata APIs. The checks walk unique, nonexistent, ambiguous, and historically irregular local-time transitions and compare exact offsets, saves, and abbreviations. Observable behavior is checked with 72 `VERIFY` assertions.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono::time_zone`, `std::chrono::sys_info`, `std::chrono::local_info`, `std::chrono`, `std::ostringstream`.
- Local scaffolding includes `empty_tag`.
- Assertion style: 0 `static_assert` check(s), 72 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- Execution enters `main` and then exercises `test_utc`, `test_unique`, `test_nonexistent`, `test_ambiguous`, `test_egypt` in source order.
- The scenario includes 1 explicit loop construct(s), typically to walk ranges, retry transitions, or stress the API repeatedly.
- Stream objects are reused across subcases, so stream state (`good`, `fail`, `eof`) is part of the observable control flow.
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
- Runtime signals: 72 `VERIFY` assertion(s).
- Environment gate: requires timezone database support at test time.
