# Research: sources/gcc/libstdc++-v3/testsuite/std/time/tzdb/links.cc

## Purpose
This runtime libstdc++ testsuite file targets `std::chrono::tzdb` database access. The file validates database versioning, zone lookup, alias handling, or exposed leap-second/link collections against the active tzdb snapshot. Observable behavior is checked with 41 `VERIFY` assertions.

## Important APIs/Data Structures
- Primary surface used here: `std::runtime_error`, `std::string_view`, `std::ofstream`, `std::chrono::tzdb`, `std::chrono::locate_zone`, `std::chrono::current_zone`.
- The file relies mostly on standard-library entities and test harness helpers, with little or no custom local scaffolding.
- Assertion style: 0 `static_assert` check(s), 41 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- Execution enters `main` and then exercises `test_link_chains`, `test_bad_links` in source order.
- The test has explicit exception-handling branches and treats a thrown library exception as part of the expected control path.
- Timezone database lookups feed the later assertions, so the file first resolves the relevant zone or database handle before comparing transition metadata.

## Dependencies
- Headers: `<chrono>`, `<fstream>`, `<testsuite_hooks.h>`.
- DejaGNU/build directives: `{ dg-do run { target c++20 } }`; `{ dg-require-effective-target tzdb }`; `{ dg-require-effective-target cxx11_abi }`; `{ dg-xfail-run-if "no weak override on AIX" { powerpc-ibm-aix* } }`.

## Integration Points
- Uses the libstdc++ testsuite hook layer, primarily `VERIFY`, for behavioral assertions.
- Hooks into the runtime tzdb loader and zone registry, so host zoneinfo data and ABI configuration materially affect the result.

## Risks
- Timezone data evolves across tzdb releases; tests that pin exact abbreviations, links, offsets, or DST boundaries are intentionally brittle against data drift.

## Test/Build Signals
- Mode: `runtime`.
- Runtime signals: 41 `VERIFY` assertion(s).
- Environment gate: requires timezone database support at test time.
