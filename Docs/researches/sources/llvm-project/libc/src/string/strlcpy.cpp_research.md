# Research: sources/llvm-project/libc/src/string/strlcpy.cpp

## Purpose
Implements the libc `strlcpy` entrypoint; it copies with destination-size bounds and returns the source length.

## Important APIs/Data Structures
- `strlcpy(char *__restrict dst, const char *__restrict src, size_t size) -> size_t` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The function implements a compact libc wrapper: validate or normalize arguments, run the local scan/copy/compare loop, and return the C API result.

## Dependencies
- local/support headers: `src/string/strlcpy.h`, `src/__support/macros/config.h`, `src/string/string_utils.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strlcpy` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Risks are mainly contract drift and missing coverage for edge cases visible at this source boundary.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 23; direct includes: 4; defined entrypoints: strlcpy.
