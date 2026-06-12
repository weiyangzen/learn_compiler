# Research: sources/icecream/tests/Makefile.flto

## Purpose
This Makefile is a focused concurrency test for LTO wrapper behavior. It intentionally starts two `-flto=auto` compile jobs and checks that the fake compiler wrapper does not run them in parallel.

## Important APIs/Data Structures
- Targets `flto1`, `flto2`, and `prepare_lock`.
- `$(CXX)` is expected to point at the `flto-g++` test wrapper.
- The shared sentinel file `flto_lockfile`.

## Control Flow
- `all` depends on both `flto1` and `flto2`.
- `prepare_lock` removes any stale lockfile before each compile target starts.
- Each compile target invokes `$(CXX)` without `-c` but with `-flto=auto`, which is the condition the test wants to exercise.

## Dependencies
- GNU Make.
- Source files `a1.cpp` and `a2.cpp`, which are not in the listed subset.
- The executable script `flto-g++`.

## Integration Points
- Paired directly with `sources/icecream/tests/flto-g++`, which fails if two jobs overlap.
- Intended to be launched from the broader test harness defined in `tests/Makefile.am`.

## Risks
- The test relies on wall-clock timing and a shared lockfile, so it can be flaky under unusual filesystem latency.
- Correctness depends on the surrounding harness setting `$(CXX)` to the fake wrapper instead of a real compiler.

## Test/Build Signals
- Successful `make -f Makefile.flto` implies the wrapper serialized the two jobs.
- A leftover or concurrently observed `flto_lockfile` indicates a regression in LTO job coordination.
