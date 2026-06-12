# Research: sources/linux/tools/perf/util/usage.c

## Purpose
Provides perf's fatal usage-reporting helper.

## Important APIs/Data Structures
- Primary symbols visible in this file: usage_builtin(), void(), usage().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
usage formats an error message, prints the global perf usage string, and exits with failure through a noreturn helper.

## Dependencies
- Direct includes observed in the file: "util.h", <stdio.h>, <stdlib.h>, <linux/compiler.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Shared by command-line parsing code through util.h.

## Risks
The helper exits immediately, so callers must not use it for recoverable parse errors.

## Test/Build Signals
- Run invalid command-line invocations and verify message formatting and nonzero exit status.
