# Research: sources/gcc/libiberty/strncasecmp.c

## Purpose
Implements an ASCII-only, case-insensitive `strncmp` replacement for targets that lack `strncasecmp`.

## Important APIs/Data Structures
Public API: `int strncasecmp (const char *s1, const char *s2, size_t n)`. Like `strcasecmp.c`, it uses a static 256-entry `charmap` to normalize uppercase and lowercase bytes.

## Control Flow
The function iterates at most `n` bytes, maps both characters through the lookup table, returns the mapped difference on mismatch, and returns zero early if it reaches a shared NUL terminator before exhausting the count.

## Dependencies
Includes `ansidecl.h` and `stddef.h`; all logic is internal to the file.

## Integration Points
Provides bounded, locale-independent case-insensitive comparisons for libiberty internals and tests.

## Risks
Semantics are byte- and ASCII-centric rather than locale aware. As with the unbounded variant, maintenance risk lies in the hard-coded table and in callers assuming Unicode-style folding.

## Test/Build Signals
No stand-alone tests are present in the listed files. The code mirrors the structure of `strcasecmp.c`, which is its clearest consistency signal.
