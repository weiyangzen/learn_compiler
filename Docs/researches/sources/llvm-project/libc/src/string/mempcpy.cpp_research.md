# Research: sources/llvm-project/libc/src/string/mempcpy.cpp

## Purpose
Implements the libc `mempcpy` entrypoint; it copies count bytes from src to dest through inline_memcpy and returns dest advanced by count.

## Important APIs/Data Structures
- `mempcpy(void *__restrict dst, const void *__restrict src, size_t count) -> void *` is defined with `LLVM_LIBC_FUNCTION`.
- Important inline helpers include: `inline_memcpy`.

## Control Flow
- The entrypoint normalizes C API arguments into byte pointers and delegates the byte operation to the appropriate inline memory utility helper.
- Uses libc null-pointer crash checks before dereferencing required string pointers.

## Dependencies
- local/support headers: `src/string/mempcpy.h`, `src/__support/macros/config.h`, `src/__support/macros/null_check.h`, `src/string/memory_utils/inline_memcpy.h`, `src/__support/common.h`; system/toolchain headers: `stddef.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `mempcpy` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- The API relies on caller-provided buffer capacity; the implementation cannot prevent overflows when the C contract is violated.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 30; direct includes: 6; defined entrypoints: mempcpy.
