# Research: sources/llvm-project/libc/src/strings/bcopy.cpp

## Purpose
Implements the libc `bcopy` entrypoint; it copies bytes with memmove-style overlap tolerance from source to destination.

## Important APIs/Data Structures
- `bcopy(const void *src, void *dst, size_t count) -> void` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_memmove`.

## Control Flow
- The entrypoint normalizes C API arguments into byte pointers and delegates the byte operation to the appropriate inline memory utility helper.

## Dependencies
- local/support headers: `src/strings/bcopy.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/string/memory_utils/inline_memmove.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `bcopy` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The API relies on caller-provided buffer capacity; the implementation cannot prevent overflows when the C contract is violated.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 20; direct includes: 4; defined entrypoints: bcopy.
