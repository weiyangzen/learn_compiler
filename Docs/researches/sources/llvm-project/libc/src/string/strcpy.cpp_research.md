# Research: sources/llvm-project/libc/src/string/strcpy.cpp

## Purpose
Implements the libc `strcpy` entrypoint; it copies a NUL-terminated string into the destination buffer.

## Important APIs/Data Structures
- `strcpy(char *__restrict dest, const char *__restrict src) -> char *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_memcpy`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/strcpy.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/memory_utils/inline_memcpy.h`, `src/string/string_utils.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strcpy` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The API relies on caller-provided buffer capacity; the implementation cannot prevent overflows when the C contract is violated.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 27; direct includes: 6; defined entrypoints: strcpy.
