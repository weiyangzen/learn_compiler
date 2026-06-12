# Research: sources/gcc/libiberty/getopt1.c

## Purpose
Adds the public GNU long-option entry points on top of the parser core in `getopt.c`.

## Important APIs/Data Structures
Exports `getopt_long` and `getopt_long_only`, both operating on arrays of `struct option`. No additional runtime data structures are introduced beyond what `getopt.c` already maintains.

## Control Flow
Both wrappers forward directly to `_getopt_internal`, selecting `long_only` mode `0` or `1`. The rest of the parse logic remains centralized in `getopt.c`.

## Dependencies
Depends on `getopt.h` and on `_getopt_internal` being linked in from `getopt.c`. It also contains glibc interface-version guards that can elide the implementation when the system copy is preferred.

## Integration Points
This file is the public compatibility layer for callers that want GNU-style long options without depending on host libc support.

## Risks
Behavior is only as correct as the shared core parser, but version/elision logic can create confusing link-time differences across hosts. API compatibility with glibc is the main maintenance constraint.

## Test/Build Signals
A `TEST` main is included for standalone parsing experiments. Build success requires headers and interface-version macros to remain aligned with the intended GNU getopt contract.
