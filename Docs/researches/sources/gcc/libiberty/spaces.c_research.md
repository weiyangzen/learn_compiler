# Research: sources/gcc/libiberty/spaces.c

## Purpose
Supplies the classic libiberty `spaces` helper, returning a pointer to a NUL-terminated run of ASCII spaces for formatting and indentation tasks.

## Important APIs/Data Structures
Public API: `const char *spaces (int count)`. The implementation keeps a static `buf` and `maxsize`; there are no exported structs or helper routines.

## Control Flow
On each call, if `count` exceeds the previously allocated maximum, the function frees the old static buffer, allocates `count + 1` bytes, back-fills the region with spaces, stores the terminator, and updates `maxsize`. It returns `buf + maxsize - count`, which means shorter requests reuse the tail of a larger cached buffer instead of reallocating.

## Dependencies
Includes `config.h`, `ansidecl.h`, and `libiberty.h`, then relies on `malloc` and `free` declarations, with a VMS-specific include path for runtime support.

## Integration Points
This routine is typically used by pretty-printers and diagnostics that want transient indentation strings without allocating new memory every time.

## Risks
The static storage makes the function non-reentrant and not thread-safe. Reallocating for a larger count invalidates earlier returned pointers. Negative counts are not validated, so callers must enforce sane inputs.

## Test/Build Signals
There is no in-file unit test or build hook. The only signal is the documented contract in the comment block and the static-cache implementation itself.
