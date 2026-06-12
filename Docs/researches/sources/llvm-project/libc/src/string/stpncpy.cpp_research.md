# Research: sources/llvm-project/libc/src/string/stpncpy.cpp

## Purpose
Implements the libc `stpncpy` entrypoint; it copies up to n characters and returns the end pointer, padding with zero bytes when the source ends early.

## Important APIs/Data Structures
- `stpncpy(char *__restrict dest, const char *__restrict src, size_t n) -> char *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_bzero`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/stpncpy.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/memory_utils/inline_bzero.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `stpncpy` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Risks are mainly contract drift and missing coverage for edge cases visible at this source boundary.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 35; direct includes: 5; defined entrypoints: stpncpy.
