# Research: sources/llvm-project/libc/src/string/strncmp.cpp

## Purpose
Implements the libc `strncmp` entrypoint; it compares at most n bytes from two strings.

## Important APIs/Data Structures
- `strncmp(const char *left, const char *right, size_t n) -> int` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_strncmp`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/strncmp.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/memory_utils/inline_strcmp.h`; system/toolchain headers: `stddef.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strncmp` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Risks are mainly contract drift and missing coverage for edge cases visible at this source boundary.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 33; direct includes: 6; defined entrypoints: strncmp.
