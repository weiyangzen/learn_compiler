# Research: sources/gcc/libsanitizer/hwasan/hwasan_malloc_bisect.h

## Purpose
This header implements the optional malloc/free bisection filter used to narrow HWASan heap tagging to a reproducible subset of allocation sites during debugging.

## Important APIs/Data Structures
Its two inline helpers are `malloc_hash(StackTrace *stack, uptr orig_size)` and `malloc_bisect(StackTrace *stack, uptr orig_size)`. The code uses `MurMur2HashBuilder` and reads the `malloc_bisect_left`, `malloc_bisect_right`, and `malloc_bisect_dump` runtime flags.

## Control Flow
`malloc_hash` hashes allocation size and up to the first six caller PCs after skipping the `__sanitizer_malloc` frame, masking each PC down to its page offset to reduce ASLR instability. `malloc_bisect` fast-paths to true when the configured range is `[0, 0]`, otherwise hashes the allocation, checks whether the hash lies inside the inclusive configured range, and optionally prints matching allocations and stack traces.

## Dependencies
It depends on `sanitizer_hash.h` and `hwasan.h` for flags and stack traces.

## Integration Points
`hwasan_allocator.cpp` uses this filter before applying malloc/free tags. That makes it a runtime tuning hook rather than a standalone feature.

## Risks
The hash intentionally trades exactness for stability, so collisions are expected. This is acceptable for debugging bisection but means it should not be treated as a precise allocation identity mechanism.

## Test/Build Signals
The `malloc_bisect_dump` print path is the clearest runtime signal. Successful compilation also confirms flag names and stack-trace structures still match the allocator code.
