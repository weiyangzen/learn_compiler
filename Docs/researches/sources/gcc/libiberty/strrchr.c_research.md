# Research: sources/gcc/libiberty/strrchr.c

## Purpose
Supplies a portable `strrchr` implementation for systems that lack it.

## Important APIs/Data Structures
Sole API: `char *strrchr (const char *s, int c)`. The function tracks the last seen match in a local pointer.

## Control Flow
A `do/while` loop scans the string from left to right, updates `rtnval` whenever the target byte matches, and returns the final saved pointer after the terminator is processed.

## Dependencies
Includes only `ansidecl.h`.

## Integration Points
This is a pure compatibility shim intended to stand in for missing libc support.

## Risks
Like `strchr.c`, the comment declares `c == '\0'` undefined even though the implementation would record the terminator if requested. That documentation mismatch is the main subtlety.

## Test/Build Signals
No local tests exist. The code is deliberately minimal.
