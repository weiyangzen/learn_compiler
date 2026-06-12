# Research: sources/llvm-project/libc/src/strings/bcmp.h

## Purpose
Declares the libc `bcmp` entrypoint or helper interface for use by implementation and build glue.

## Important APIs/Data Structures
- Visible declarations include: `int bcmp(const void *lhs, const void *rhs, size_t count);`.
- Include guard: `LLVM_LIBC_SRC_STRINGS_BCMP_H`.

## Control Flow
- This header has no runtime control flow; it exposes declarations, include guards, and the namespace boundary consumed by implementation files and generated entrypoint objects.

## Dependencies
- local/support headers: `src/__support/macros/config.h`; system/toolchain headers: `stddef.h`.

## Integration Points
- Included by implementation files in this subset to share declarations or small helpers while preserving LLVM libc namespace isolation.

## Risks
- The main risk is interface drift between declarations and the implementation files that include this header.

## Test/Build Signals
- Build signal is successful compilation of every implementation that includes this header.

## Source Facts
- source lines: 21; direct includes: 2.
