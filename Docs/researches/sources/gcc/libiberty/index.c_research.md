# Research: sources/gcc/libiberty/index.c

## Purpose
Supplies the obsolete BSD `index` interface in terms of `strchr`.

## Important APIs/Data Structures
Exports `index(const char *s, int c)`. There are no data structures.

## Control Flow
The function simply forwards its arguments to `strchr` and returns that result.

## Dependencies
Depends on an external `strchr` declaration and the C runtime.

## Integration Points
This is a compatibility shim for old code that still calls `index`.

## Risks
Risk is negligible; the main issue is preserving legacy API availability rather than semantics.

## Test/Build Signals
No self-test exists. If it links, it almost certainly works.
