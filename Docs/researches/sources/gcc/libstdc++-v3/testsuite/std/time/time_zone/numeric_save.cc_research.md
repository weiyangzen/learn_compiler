# Research: sources/gcc/libstdc++-v3/testsuite/std/time/time_zone/numeric_save.cc

## Purpose
This runtime libstdc++ testsuite file targets C++20 timezone and transition metadata APIs. { dg-xfail-run-if "no weak override on AIX" { powerpc-ibm-aix* } } When a Zone line specifies a numeric value as its RULES field, that Observable behavior is checked with 11 `VERIFY` assertions.

## Important APIs/Data Structures
- Primary surface used here: `std::chrono::time_zone`, `std::chrono::sys_info`, `std::chrono::local_info`, `std::chrono`, `std::ofstream`.
- The file relies mostly on standard-library entities and test harness helpers, with little or no custom local scaffolding.
- Assertion style: 0 `static_assert` check(s), 11 `VERIFY` check(s), 0 expected error marker(s), and 0 expected warning marker(s) detected in the source.

## Control Flow
- Execution enters `main` directly; the file keeps its scenario inline instead of factoring through helper tests.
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
- Runtime signals: 11 `VERIFY` assertion(s).
- Environment gate: requires timezone database support at test time.
