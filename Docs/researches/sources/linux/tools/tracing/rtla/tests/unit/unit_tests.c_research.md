# Research: sources/linux/tools/tracing/rtla/tests/unit/unit_tests.c

## Purpose
`unit_tests.c` provides C unit coverage for selected RTLA utility helpers.

## Important APIs/Data Structures
It uses the Check framework macros `START_TEST`, `ck_assert*`, `Suite`, `TCase`, and `SRunner`. It includes `../../src/utils.h` and defines a local `nr_cpus` global needed by `parse_cpu_set()`.

## Control Flow
Three tests are registered into a `utils` suite. `test_strtoi()` checks valid integers, bounds, empty strings, trailing text, and trailing whitespace. `test_parse_cpu_set()` validates individual CPUs, lists, ranges, combined lists, and invalid values. `test_parse_prio()` validates FIFO, RR, OTHER, DEADLINE, and invalid priority specifications. `main()` runs the suite and exits success only when no tests fail.

## Dependencies
It depends on libcheck, libc scheduler constants, `utils.c` implementations at link time, and `nr_cpus` being set for CPU parsing cases.

## Integration Points
The tests validate helper behavior used by RTLA command parsers and runtime scheduler setup. `Makefile.unit` builds and runs this file.

## Risks
Only a subset of utility functions is covered. The scheduler tests depend on platform priority ranges matching normal Linux values. Deadline policy is checked numerically as `6U`, mirroring the local fallback constant.

## Test/Build Signals
Run through `make unit-tests` when `feature-libcheck=1`. A passing run exits zero from the Check runner.
