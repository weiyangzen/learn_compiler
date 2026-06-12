# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_checks.h

## Purpose
Provides shared inline validation helpers for sanitizer allocator frontends.

## Important APIs/Data Structures
Declares `SetErrnoToENOMEM` and defines `SetErrnoOnNull`, `CheckAlignedAllocAlignmentAndSize`, `CheckPosixMemalignAlignment`, `CheckForCallocOverflow`, and `CheckForPvallocOverflow`.

## Control Flow
`SetErrnoOnNull` sets ENOMEM only when the pointer is null. Alignment checks validate power-of-two and size multiple rules, with POSIX and non-POSIX differences for `aligned_alloc`. Overflow helpers detect multiplication overflow and page-rounding wraparound.

## Dependencies
Depends on sanitizer internal definitions, common utilities such as `IsPowerOfTwo` and `RoundUpTo`, and platform macros.

## Integration Points
Used by sanitizer allocator implementations and malloc interceptors to enforce API contracts before allocating or to set errno on nullable failures.

## Risks
The comment instructs callers to return their policy's bad-request result after failed checks; the header does not enforce that. `CheckForPvallocOverflow` relies on `RoundUpTo` behavior and can only detect wrap after rounding.

## Test/Build Signals
Allocator unit tests for invalid `aligned_alloc`, `posix_memalign`, `calloc`, and `pvalloc` inputs are the direct signal.

