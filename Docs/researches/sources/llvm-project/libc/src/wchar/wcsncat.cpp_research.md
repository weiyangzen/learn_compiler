# Research: sources/llvm-project/libc/src/wchar/wcsncat.cpp

## Purpose
Implements `wcsncat`, which appends at most n wide characters from one string to another, inside `LIBC_NAMESPACE_DECL` using the LLVM libc entrypoint macro.

## Important APIs/Data Structures
Primary callable(s): `wchar_t * wcsncat(wchar_t *__restrict s1, const wchar_t *__restrict s2, size_t n)`.

## Control Flow
finds the current destination length, copies up to n non-NUL source characters, appends a terminator, and returns the original destination pointer.

## Dependencies
Includes: `src/wchar/wcsncat.h`, `hdr/types/size_t.h`, `hdr/types/wchar_t.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/string_utils.h`.

## Integration Points
Pairs with `sources/llvm-project/libc/src/wchar/wcsncat.h`; the symbol is built as a libc wchar entrypoint and may be referenced by generated public `<wchar.h>` declarations.

## Risks
Main risks are C/POSIX semantic edge cases: NUL handling, truncation return values, restartable conversion state, errno propagation, and overlap or buffer-size assumptions.

## Test/Build Signals
Expected signals are libc wchar unit tests plus successful entrypoint compilation. Boundary tests should cover empty strings, zero sizes, null-state conversions, errno paths, and exact truncation behavior where applicable.
