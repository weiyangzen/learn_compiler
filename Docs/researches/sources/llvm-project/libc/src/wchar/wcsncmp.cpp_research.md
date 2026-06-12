# Research: sources/llvm-project/libc/src/wchar/wcsncmp.cpp

## Purpose
Implements `wcsncmp`, which compares two wide strings for at most n characters, inside `LIBC_NAMESPACE_DECL` using the LLVM libc entrypoint macro.

## Important APIs/Data Structures
Primary callable(s): `int wcsncmp(const wchar_t *left, const wchar_t *right, size_t n)`.

## Control Flow
crashes on null arguments, exits immediately for n zero, otherwise compares pairwise until a difference, NUL, or the limit is reached. Null arguments covered by explicit `LIBC_CRASH_ON_NULLPTR` checks abort rather than returning an error code.

## Dependencies
Includes: `src/wchar/wcsncmp.h`, `hdr/types/size_t.h`, `hdr/types/wchar_t.h`, `src/__support/common.h`, `src/__support/macros/null_check.h`.

## Integration Points
Pairs with `sources/llvm-project/libc/src/wchar/wcsncmp.h`; the symbol is built as a libc wchar entrypoint and may be referenced by generated public `<wchar.h>` declarations.

## Risks
Main risks are C/POSIX semantic edge cases: NUL handling, truncation return values, restartable conversion state, errno propagation, and overlap or buffer-size assumptions.

## Test/Build Signals
Expected signals are libc wchar unit tests plus successful entrypoint compilation. Boundary tests should cover empty strings, zero sizes, null-state conversions, errno paths, and exact truncation behavior where applicable.
