# Research: sources/llvm-project/libc/src/strings/rindex.cpp

## Purpose
Implements the libc `rindex` entrypoint; it BSD alias that forwards to strrchr-style last-character search.

## Important APIs/Data Structures
- `rindex(const char *src, int c) -> char *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The function implements a compact libc wrapper: validate or normalize arguments, run the local scan/copy/compare loop, and return the C API result.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/strings/rindex.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/string_utils.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `rindex` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Risks are mainly contract drift and missing coverage for edge cases visible at this source boundary.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 23; direct includes: 5; defined entrypoints: rindex.
