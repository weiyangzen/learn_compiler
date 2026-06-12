# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/wrappers_c_checks.h

## Purpose
Contains shared validation helpers for Scudo C allocation wrappers.

## Important APIs/Data Structures
APIs include `setErrnoOnNull`, `checkAlignedAllocAlignmentAndSize`, `checkPosixMemalignAlignment`, `checkForCallocOverflow`, and `checkForPvallocOverflow`.

## Control Flow
Wrappers call these helpers before allocator entry; overflow checks use compiler builtins where available and fall back to multiplication/division.

## Dependencies
Depends on Scudo common helpers for power-of-two, alignment, rounding, word size, and errno.

## Integration Points
Centralizes ABI validation so C wrappers report consistent errors and fatal diagnostics.

## Risks
Builtin overloads depend on `uptr` matching expected unsigned types. `roundUp`-based pvalloc overflow assumes page size is a power of two.

## Test/Build Signals
Build signals cover 32-bit and 64-bit word sizes. Runtime tests should exercise overflow boundaries and invalid alignments.
