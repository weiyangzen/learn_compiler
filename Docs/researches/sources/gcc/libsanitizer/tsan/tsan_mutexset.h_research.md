# Research: sources/gcc/libsanitizer/tsan/tsan_mutexset.h

## Purpose
This header declares the compact mutex-tracking container used by ThreadSanitizer threads to remember currently held locks.

## Important APIs/Data Structures
- `MutexSet::kMaxSize = 16` bounds the number of tracked held mutexes.
- `MutexSet::Desc` stores lock address, stack ID, sequence number, recursion count, and read/write mode.
- Public operations: `Reset`, `AddAddr`, `DelAddr`, `Size`, `Get`.
- `DynamicMutexSet` is a heap-backed convenience wrapper around `MutexSet`.
- `SANITIZER_GO` specializations turn the whole structure into a no-op for Go builds.

## Control Flow
- This file is primarily declarative, but it also contains inline Go-specific no-op implementations that compile out mutex tracking in Go mode.

## Dependencies
- Only `tsan_defs.h` is included directly.

## Integration Points
- Thread state and report-generation code depend on this container to surface held-lock context.
- The allocator-backed `DynamicMutexSet` bridges this header with `tsan_mman` in non-Go builds.

## Risks
- The fixed-size design is an intentional approximation; users of this API must not assume a complete lock history.
- The Go no-op implementation means callers must tolerate the container being empty on that platform family.

## Test/Build Signals
- The explicit `SANITIZER_GO` branch is a strong portability signal: non-Go and Go builds have materially different behavior even though they share the same API shape.

