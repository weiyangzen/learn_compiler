# Research: sources/llvm-project/libc/src/wchar/wcslcpy.cpp

## Purpose
Implements `wcslcpy`, which copies a wide string into a bounded destination buffer and returns the full source length, inside `LIBC_NAMESPACE_DECL` using the LLVM libc entrypoint macro.

## Important APIs/Data Structures
Primary callable(s): `size_t wcslcpy(wchar_t *__restrict dst, const wchar_t *__restrict src, size_t dstsize)`.

## Control Flow
measures the source first, handles zero-sized destinations without writes, then copies at most dstsize - 1 wide characters and writes a terminator.

## Dependencies
Includes: `src/wchar/wcslcpy.h`, `hdr/types/size_t.h`, `hdr/types/wchar_t.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/string_utils.h`.

## Integration Points
Pairs with `sources/llvm-project/libc/src/wchar/wcslcpy.h`; the symbol is built as a libc wchar entrypoint and may be referenced by generated public `<wchar.h>` declarations.

## Risks
Main risks are C/POSIX semantic edge cases: NUL handling, truncation return values, restartable conversion state, errno propagation, and overlap or buffer-size assumptions.

## Test/Build Signals
Expected signals are libc wchar unit tests plus successful entrypoint compilation. Boundary tests should cover empty strings, zero sizes, null-state conversions, errno paths, and exact truncation behavior where applicable.
