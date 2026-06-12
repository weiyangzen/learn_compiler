# Research: sources/gcc/libstdc++-v3/testsuite/std/time/zoned_time/custom.cc

## Purpose
This runtime libstdc++ testsuite file targets `std::chrono::zoned_time`. It proves that `zoned_time` can be customized through a user-provided zone pointer type and a specialized `zoned_traits`. Observable behavior is checked with 2 `VERIFY` assertions.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono`, `std::chrono::locate_zone`, `std::chrono::sys_time`, `std::string_view`, `std::chrono::current_zone`, `std::chrono::zoned_time`.
- Local scaffolding includes `local_tz`, `indirect_cmp`, `std`.
- Assertion style: 0 `static_assert` check(s), 2 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- Execution enters `main` and then exercises `test_custom_tzptr` in source order.
- Timezone database lookups feed the later assertions, so the file first resolves the relevant zone or database handle before comparing transition metadata.

## Dependencies
- Headers: `<chrono>`, `<set>`, `<stdexcept>`, `<testsuite_hooks.h>`.
- DejaGNU/build directives: `{ dg-do run { target c++20 } }`; `{ dg-require-effective-target tzdb }`.

## Integration Points
- Uses the libstdc++ testsuite hook layer, primarily `VERIFY`, for behavioral assertions.
- Hooks into the runtime tzdb loader and zone registry, so host zoneinfo data and ABI configuration materially affect the result.

## Risks
- Timezone data evolves across tzdb releases; tests that pin exact abbreviations, links, offsets, or DST boundaries are intentionally brittle against data drift.

## Test/Build Signals
- Mode: `runtime`.
- Runtime signals: 2 `VERIFY` assertion(s).
- Environment gate: requires timezone database support at test time.
