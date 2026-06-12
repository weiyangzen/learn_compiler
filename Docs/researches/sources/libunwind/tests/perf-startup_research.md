# Research: sources/libunwind/tests/perf-startup

## Purpose
Benchmarks process startup overhead for plain execution versus `LD_PRELOAD` of generic and platform-specific libunwind shared objects.

## Important APIs/Data Structures
- shell entrypoints/commands: printf, echo
- variables: platform, LIBUNWIND, LIBUNWIND_PLAT, warmup, nsec1, nsec2, nsec3

## Control Flow
Execution is linear shell control flow: parse positional parameters, set up helper variables, run the required commands, and propagate the final tool exit status unless the script explicitly intercepts failures.

## Dependencies
- system/library features touched directly: fork

## Integration Points
- Integration is narrow: this file mainly serves its local translation unit or build step.

## Risks
- The shell wrappers assume external utilities, executable permissions, and predictable path layout in the test directory.

## Test/Build Signals
- Produces timing output in nanoseconds per execution for three startup configurations, so the signal is comparative performance rather than pass/fail assertions.
