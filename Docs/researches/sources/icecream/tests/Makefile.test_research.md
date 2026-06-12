# Research: sources/icecream/tests/Makefile.test

## Purpose
This Makefile builds a small multi-object test program from `make1.cpp` through `make10.cpp`. It exists to exercise distributed compilation across many compilation units.

## Important APIs/Data Structures
- `SOURCES` enumerates the ten `.cpp` fixtures.
- `OBJS` maps those sources into `$(OUTDIR)` object paths.
- Targets: `maketest`, pattern rule `$(OUTDIR)/%.o`, and `clean`.

## Control Flow
- `all` depends on `maketest`.
- Each source is compiled separately to an object under `$(OUTDIR)`.
- The final link step combines all objects into `$(OUTDIR)/maketest`.
- `clean` removes generated objects and the linked binary.

## Dependencies
- GNU Make.
- `$(CXX)` and `$(OUTDIR)` from the surrounding test harness.
- Sources `make1.cpp` through `make10.cpp` and their shared include `make.h`.

## Integration Points
- Works with the `make*.cpp` fixtures to create enough parallel compile work for scheduler-related tests.
- Likely launched by the shell test harness referenced in `tests/Makefile.am`.

## Risks
- The Makefile assumes `$(OUTDIR)` already exists.
- The pattern rule uses `$^` rather than `$<`, which works here because each compile target has one prerequisite but is slightly loose.

## Test/Build Signals
- A successful build confirms the wrapper can compile and link multiple independent sources.
- `clean` provides the reset step expected by repeated test runs.
