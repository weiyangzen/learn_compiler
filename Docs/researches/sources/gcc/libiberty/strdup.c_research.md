# Research: sources/gcc/libiberty/strdup.c

## Purpose
Supplies a portable `strdup` fallback that copies a string into freshly allocated heap storage.

## Important APIs/Data Structures
Public API: `char *strdup (const char *s)`. It depends on `strlen`, `malloc`, and `memcpy`; there are no custom structs.

## Control Flow
The function computes `strlen(s) + 1`, allocates exactly that many bytes, returns `NULL` on allocation failure, and otherwise copies the entire string including the terminator with `memcpy`.

## Dependencies
Includes `ansidecl.h` and `stddef.h`, then references external allocation and string primitives.

## Integration Points
Used wherever libiberty wants a standard duplication helper without assuming libc support.

## Risks
This variant is intentionally non-fatal on allocation failure, so callers must check for `NULL`. Overcommit behavior and ownership are entirely caller-managed.

## Test/Build Signals
There is no dedicated test in the listed files. The implementation is intentionally tiny and compatibility-focused.
