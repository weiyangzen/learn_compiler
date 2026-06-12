# Research: sources/gcc/libiberty/stack-limit.c

## Purpose
Provides a portability wrapper that attempts to raise the process soft stack limit to a caller-preferred size when the host exposes `getrlimit`/`setrlimit`.

## Important APIs/Data Structures
Sole API: `void stack_limit_increase (unsigned long pref)`. No exported data structures exist.

## Control Flow
The body is almost entirely conditional compilation. When the host has `RLIMIT_STACK`, `getrlimit`, `setrlimit`, and `RLIM_INFINITY`, the function reads the current soft/hard limits, checks whether the current soft limit is finite and below `pref`, caps the new soft limit to the hard limit if necessary, and calls `setrlimit`. On unsupported hosts the function compiles to a no-op.

## Dependencies
Includes `config.h`, `ansidecl.h`, optional `stdint.h`, and optional `sys/resource.h`. It is controlled by configure-time feature macros rather than runtime probing.

## Integration Points
This helper is intended for front ends or utilities that know they may recurse deeply and want a best-effort stack increase without host-specific call sites.

## Risks
Failure of `setrlimit` is ignored, so callers get no success/failure signal. The routine only increases the soft limit and never validates whether `pref` is reasonable for the platform or security policy.

## Test/Build Signals
There are no tests in the listed files. The compile-time macro guards are the main build signal, showing the function is expected to be safely absent in reduced environments.
