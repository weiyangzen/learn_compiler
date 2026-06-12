# Research: sources/llvm-project/compiler-rt/lib/hwasan/hwasan_malloc_bisect.h

## Purpose
This header implements allocation-site bisection for HWASan heap tagging. It allows users to tag only allocations whose stack/size hash falls within configured bounds.

## Important APIs/Data Structures
The file defines `malloc_hash(StackTrace *stack, uptr orig_size)` and `malloc_bisect(StackTrace *stack, uptr orig_size)`. It uses `MurMur2HashBuilder` and reads `malloc_bisect_left`, `malloc_bisect_right`, and `malloc_bisect_dump` from HWASan flags.

## Control Flow
`malloc_bisect` returns true when both bounds are zero, when no stack is available, or when the computed hash is inside the configured inclusive range. If dumping is enabled, it prints the hash, size, and stack trace for selected allocations.

## Dependencies
It depends on sanitizer hashing support and `hwasan.h` for flags, stack-trace types, and printing. Hashing intentionally skips frame 0 and uses page offsets from up to seven stack frames to reduce rebuild and ASLR instability.

## Integration Points
`hwasan_allocator.cpp` calls `malloc_bisect` before malloc tagging and free tagging. This makes the header part of allocator diagnostics and bug-isolation workflows.

## Risks
Restricting tagging can hide memory bugs outside the selected hash range. Hash stability is approximate, not a permanent ABI. Dumping stack traces can be noisy and may perturb timing-sensitive tests.

## Test/Build Signals
Allocator tests with `HWASAN_OPTIONS=malloc_bisect_*` validate range behavior. Build success confirms inline use in allocator code.
