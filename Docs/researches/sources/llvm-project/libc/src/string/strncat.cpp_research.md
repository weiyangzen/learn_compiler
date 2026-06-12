# Research: sources/llvm-project/libc/src/string/strncat.cpp

## Purpose
Implements the libc `strncat` entrypoint; it appends at most n bytes and always terminates the destination string.

## Important APIs/Data Structures
- `strncat(char *__restrict dest, const char *__restrict src, size_t count) -> char *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The function implements a compact libc wrapper: validate or normalize arguments, run the local scan/copy/compare loop, and return the C API result.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/strncat.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/string_utils.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strncat` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The API relies on caller-provided buffer capacity; the implementation cannot prevent overflows when the C contract is violated.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 34; direct includes: 5; defined entrypoints: strncat.
