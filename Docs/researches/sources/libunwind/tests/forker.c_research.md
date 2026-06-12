# Research: sources/libunwind/tests/forker.c

## Purpose
Measures per-execution overhead by repeatedly forking and `execve()`-ing another test program.

## Important APIs/Data Structures
`fork()`, `execve()`, `waitpid()`, `gettimeofday()`.

## Control Flow
Parses a repetition count and target program from the command line, runs the child program that many times, fails immediately if any child exits nonzero, and finally reports average nanoseconds per execution.

## Dependencies
Only standard Unix process APIs.

## Integration Points
Built as a static `forker` utility in `tests/Makefile.am`; it supports the broader test/perf harness rather than libunwind API semantics directly.

## Risks
Results reflect full process startup cost, not just libunwind cost. Static linking and environment differences can dominate timings.

## Test/Build Signals
Listed under `noinst_PROGRAMS_cdep` with `forker_LDFLAGS = -static` in `Makefile.am`.
