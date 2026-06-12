# Research: sources/llvm-project/libc/src/string/strrchr.cpp

## Purpose
Implements the libc `strrchr` entrypoint; it finds the final occurrence of a character in a NUL-terminated string.

## Important APIs/Data Structures
- `strrchr(const char *src, int c) -> char *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The function implements a compact libc wrapper: validate or normalize arguments, run the local scan/copy/compare loop, and return the C API result.

## Dependencies
- local/support headers: `src/string/strrchr.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/string_utils.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strrchr` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The implementation assumes valid NUL-terminated inputs unless the specific API accepts bounded memory; invalid pointers or missing terminators can over-read.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 21; direct includes: 4; defined entrypoints: strrchr.
