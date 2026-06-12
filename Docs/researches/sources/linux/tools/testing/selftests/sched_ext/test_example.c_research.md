# Research: sources/linux/tools/testing/selftests/sched_ext/test_example.c

## Purpose
Self-test for the sched_ext runner infrastructure itself, validating setup/run/cleanup ordering and context passing.

## Important APIs/Data Structures
Uses static booleans `setup_called`, `run_called`, `cleanup_called`, an integer context value, callbacks `setup`, `run`, `cleanup`, and a `struct scx_test` named `example`.

## Control Flow
Setup marks setup called and stores a context pointer. Run asserts setup happened, run/cleanup have not, validates the context value, marks run called, and passes. Cleanup asserts run happened and cleanup has not, then marks cleanup called.

## Dependencies
Depends only on `scx_test.h` assertion macros and runner callback sequencing.

## Integration Points
Registered as a normal sched_ext runner test to validate the harness before or among real scheduler tests.

## Risks
Because it uses global state, repeated invocation in the same process would fail unless state is reset; the runner executes it once.

## Test/Build Signals
Pass confirms callback order and context propagation in `runner.c`.
