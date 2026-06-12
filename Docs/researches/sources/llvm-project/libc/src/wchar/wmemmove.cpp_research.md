# Research: sources/llvm-project/libc/src/wchar/wmemmove.cpp

## Purpose
Implements `wmemmove`, which moves a wide memory region with overlap support, inside `LIBC_NAMESPACE_DECL` using the LLVM libc entrypoint macro.

## Important APIs/Data Structures
Primary callable(s): `wchar_t * wmemmove(wchar_t * dest, const wchar_t *src, size_t n)`.

## Control Flow
crashes on null inputs, calls __builtin_memmove for n * sizeof(wchar_t), and returns the destination. Null arguments covered by explicit `LIBC_CRASH_ON_NULLPTR` checks abort rather than returning an error code.

## Dependencies
Includes: `src/wchar/wmemmove.h`, `hdr/types/size_t.h`, `hdr/types/wchar_t.h`, `src/__support/common.h`, `src/__support/macros/null_check.h`.

## Integration Points
Pairs with `sources/llvm-project/libc/src/wchar/wmemmove.h`; the symbol is built as a libc wchar entrypoint and may be referenced by generated public `<wchar.h>` declarations.

## Risks
Main risks are C/POSIX semantic edge cases: NUL handling, truncation return values, restartable conversion state, errno propagation, and overlap or buffer-size assumptions.

## Test/Build Signals
Expected signals are libc wchar unit tests plus successful entrypoint compilation. Boundary tests should cover empty strings, zero sizes, null-state conversions, errno paths, and exact truncation behavior where applicable.
