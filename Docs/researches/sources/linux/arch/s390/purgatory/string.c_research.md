# Research: sources/linux/arch/s390/purgatory/string.c

## Purpose
Reuses the architecture string implementation for purgatory so the freestanding runtime gets
`memcmp` and related helpers without maintaining a second copy.

## Important APIs/Data Structures
The important detail is the macro `__HAVE_ARCH_MEMCMP` followed by inclusion of `../lib/string.c`.
There are no standalone functions authored in this file.

## Control Flow
Control flow is preprocessor-only: defining the macro selects the architecture implementation path
inside the included source. The resulting compiled object contributes the required string helpers to
purgatory.

## Dependencies
Depends on the neighboring s390 string implementation in `arch/s390/lib/string.c`. It also depends
on the purgatory build using freestanding flags compatible with the imported code.

## Integration Points
Integration is purely build-time but valuable: `purgatory.c` needs `memcmp`, and this file provides
it in the same freestanding binary. That avoids linking against generic kernel string objects that
would bring unwanted dependencies.

## Risks
The main risk is hidden coupling to the included implementation file; changes there can silently
change purgatory behavior. Because the file is just an include shim, debugging behavior back to this
location can be non-obvious.

## Test/Build Signals
Build signals are the tiny line count and the successful production of `string.o` in the purgatory
object list. No independent tests exist here.
