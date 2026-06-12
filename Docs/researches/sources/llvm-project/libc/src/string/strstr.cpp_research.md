# Research: sources/llvm-project/libc/src/string/strstr.cpp

## Purpose
Implements the libc `strstr` entrypoint; it searches for a substring using inline_strstr with a direct byte comparator.

## Important APIs/Data Structures
- `strstr(const char *haystack, const char *needle) -> char *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_strstr`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/strstr.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/memory_utils/inline_strstr.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strstr` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The implementation assumes valid NUL-terminated inputs unless the specific API accepts bounded memory; invalid pointers or missing terminators can over-read.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 27; direct includes: 5; defined entrypoints: strstr.
