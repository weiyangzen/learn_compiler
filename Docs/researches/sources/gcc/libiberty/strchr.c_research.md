# Research: sources/gcc/libiberty/strchr.c

## Purpose
Provides a minimal portable `strchr` implementation for systems missing the libc function.

## Important APIs/Data Structures
Sole API: `char *strchr (const char *s, int c)`. No auxiliary data structures are used.

## Control Flow
The routine scans forward with a `do/while`, returning immediately when `*s == c`. If it reaches the terminating NUL without a match, it returns `0`.

## Dependencies
Includes only `ansidecl.h`.

## Integration Points
This fallback underpins other compatibility routines in the same directory, notably `strstr.c`.

## Risks
The accompanying comment says behavior is undefined when `c` is NUL even though the loop would in practice match it; that mismatch between documentation and implementation is the main maintenance surprise.

## Test/Build Signals
No tests or build hooks are embedded. Its reuse by `strstr.c` is the primary integration signal.
