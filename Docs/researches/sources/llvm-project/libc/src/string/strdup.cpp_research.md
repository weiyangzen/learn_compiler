# Research: sources/llvm-project/libc/src/string/strdup.cpp

## Purpose
Implements the libc `strdup` entrypoint; it allocates a new buffer, copies the source string including NUL, and returns it.

## Important APIs/Data Structures
- `strdup(const char *src) -> char *` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The implementation computes the required length, allocates storage, copies the selected bytes, appends a terminator, and returns null if allocation fails.
- Writes `libc_errno` on failing syscall/support-wrapper paths.

## Dependencies
- local/support headers: `src/string/strdup.h`, `hdr/stdlib_macros.h`, `src/__support/libc_errno.h`, `src/__support/macros/config.h`, `src/string/allocating_string_utils.h`, `src/string/memory_utils/inline_memcpy.h`, `src/__support/common.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strdup` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Allocation failure and size calculations are observable API behavior; off-by-one errors would affect the copied terminator.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 29; direct includes: 7; defined entrypoints: strdup.
