# Research: sources/llvm-project/libc/src/string/strcmp.cpp

## Purpose
Implements the libc `strcmp` entrypoint; it compares two NUL-terminated strings lexicographically.

## Important APIs/Data Structures
- `strcmp(const char *left, const char *right) -> int` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_strcmp`.

## Control Flow
- The function performs null checks where required, converts inputs to unsigned byte/string views, and delegates the core scan/copy/compare loop to inline memory/string utility helpers.

## Dependencies
- local/support headers: `src/string/strcmp.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_strcmp.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strcmp` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The implementation assumes valid NUL-terminated inputs unless the specific API accepts bounded memory; invalid pointers or missing terminators can over-read.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 24; direct includes: 4; defined entrypoints: strcmp.
