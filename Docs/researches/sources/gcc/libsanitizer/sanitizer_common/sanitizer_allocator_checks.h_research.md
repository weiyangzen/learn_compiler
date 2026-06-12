# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_checks.h

## Purpose
This header provides shared parameter-validation helpers for sanitizer allocator front ends. It centralizes common alignment and overflow checks so allocator implementations do not re-encode the same rules.

## Important APIs/data structures
- `SetErrnoToENOMEM()` declaration and inline `SetErrnoOnNull()` wrapper.
- `CheckAlignedAllocAlignmentAndSize()` for `aligned_alloc`-style constraints.
- `CheckPosixMemalignAlignment()` for POSIX alignment rules.
- `CheckForCallocOverflow()` and `CheckForPvallocOverflow()` for size arithmetic validation.

## Control flow
All logic is inline and straightforward: validate power-of-two and size-multiple properties, or detect wraparound by comparing against `size_t` limits and rounded page-size results.

## Dependencies
It includes `sanitizer_internal_defs.h`, `sanitizer_common.h`, and `sanitizer_platform.h` and relies on one out-of-line implementation from `sanitizer_allocator_checks.cpp`.

## Integration points
These helpers are reused by allocator implementations and by `sanitizer_allocator_dlsym.h`. They effectively define the frontend API contract for how invalid alignment or overflow requests are recognized before policy-specific handling kicks in.

## Risks
Correctness depends on callers honoring the documented failure policy pattern instead of ignoring a failed check. The POSIX/non-POSIX branch in `CheckAlignedAllocAlignmentAndSize` is also a portability hotspot.

## Test/build signals
This is header-only logic backed by a single `errno` helper. The function set is a clear test checklist for allocator API validation, especially around overflow cases and cross-platform alignment semantics.
