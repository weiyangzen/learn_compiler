# Research: sources/llvm-project/libc/src/string/strnlen_s.cpp

## Purpose
Implements the libc `strnlen_s` entrypoint; it bounds-checked string length helper that returns zero for null input.

## Important APIs/Data Structures
- `strnlen_s(const char *s, size_t n) -> size_t` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The function implements a compact libc wrapper: validate or normalize arguments, run the local scan/copy/compare loop, and return the C API result.

## Dependencies
- local/support headers: `src/string/strnlen_s.h`, `hdr/types/size_t.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/string_utils.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strnlen_s` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Risks are mainly contract drift and missing coverage for edge cases visible at this source boundary.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 21; direct includes: 5; defined entrypoints: strnlen_s.
