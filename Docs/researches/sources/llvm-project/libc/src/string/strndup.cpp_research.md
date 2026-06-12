# Research: sources/llvm-project/libc/src/string/strndup.cpp

## Purpose
Implements the libc `strndup` entrypoint; it allocates and copies at most n bytes, adding a terminator.

## Important APIs/Data Structures
- `strndup(const char *src, size_t size) -> char *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_memcpy`.

## Control Flow
- The implementation computes the required length, allocates storage, copies the selected bytes, appends a terminator, and returns null if allocation fails.

## Dependencies
- local/support headers: `src/string/strndup.h`, `src/__support/CPP/new.h`, `src/__support/alloc-checker.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_memcpy.h`, `src/string/string_utils.h`; system/toolchain headers: `stddef.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `strndup` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Allocation failure and size calculations are observable API behavior; off-by-one errors would affect the copied terminator.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 36; direct includes: 8; defined entrypoints: strndup.
