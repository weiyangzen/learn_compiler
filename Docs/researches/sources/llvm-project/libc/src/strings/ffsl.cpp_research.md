# Research: sources/llvm-project/libc/src/strings/ffsl.cpp

## Purpose
Implements the libc `ffsl` entrypoint; it returns the one-based index of the least significant set bit in a long.

## Important APIs/Data Structures
- `ffsl(long i) -> int` is defined with `LLVM_LIBC_FUNCTION`.

## Control Flow
- The implementation handles zero as a special case, then uses least-significant-bit helpers to return a one-based bit index.

## Dependencies
- local/support headers: `src/strings/ffsl.h`, `src/__support/common.h`, `src/__support/macros/config.h`, `src/__support/math_extras.h`.

## Integration Points
- Exports the `LIBC_NAMESPACE` implementation of `ffsl` through the matching header and LLVM libc entrypoint machinery.
- It integrates with support headers listed above rather than calling the platform libc implementation.

## Risks
- Risks are mainly contract drift and missing coverage for edge cases visible at this source boundary.

## Test/Build Signals
- Build signal is successful compilation as a libc entrypoint object with its matching public header.
- Runtime tests should cover empty inputs, one-byte inputs, boundary lengths, not-found cases, and aliasing/overlap where the C contract permits it.

## Source Facts
- source lines: 20; direct includes: 4; defined entrypoints: ffsl.
