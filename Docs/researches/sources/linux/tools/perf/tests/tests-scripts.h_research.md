# Research: sources/linux/tools/perf/tests/tests-scripts.h

## Purpose
Header exposing shell-script test-suite discovery to the perf test registry. It is compiled into the perf test binary or included by the perf test registry and uses the local test result convention from `tests.h`.

## Important APIs/data structures
- Key includes: `tests.h`.
- Structs or struct declarations used here include `test_suite`.
- Important macros/constants include `TESTS_SCRIPTS_H`.

## Control flow
- Control flow is helper-oriented: callers from other perf test code invoke the declared functions or consume the declarations when building the test registry.

## Dependencies
- local perf util/test headers and the system headers listed above.

## Integration points
- Bridges C test discovery to the shell scripts under `tools/perf/tests/shell`, preserving script descriptions and exclusive-test flags.

## Risks
- test behavior can vary with kernel perf permissions and host hardware capabilities.

## Test/build signals
- build signal is successful compilation into the perf test binary with all referenced local headers available.
