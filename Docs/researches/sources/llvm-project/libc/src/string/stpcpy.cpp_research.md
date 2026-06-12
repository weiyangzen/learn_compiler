# Research: sources/llvm-project/libc/src/string/stpcpy.cpp

## Purpose
Implements the libc `stpcpy` entrypoint; it copies a NUL-terminated string and returns a pointer to the written terminator.

## Important APIs/Data Structures
- `stpcpy(char *__restrict dest, const char *__restrict src) -> char *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_memcpy`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.

## Dependencies
- local/support headers: `src/string/stpcpy.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_memcpy.h`, `src/string/string_utils.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `stpcpy` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The API relies on caller-provided buffer capacity; the implementation cannot prevent overflows when the C contract is violated.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 29; direct includes: 5; defined entrypoints: stpcpy.
