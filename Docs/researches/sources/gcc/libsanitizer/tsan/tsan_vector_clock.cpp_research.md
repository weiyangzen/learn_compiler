# Research: sources/gcc/libsanitizer/tsan/tsan_vector_clock.cpp

## Purpose
Implements the fixed-size vector-clock operations used for ThreadSanitizer happens-before reasoning across threads and synchronization objects.

## Important APIs/Data Structures
- Key APIs/symbols: `VectorClock`, `Reset`, `Acquire`, `AllocClock`, `UNLIKELY`, `Release`, `ReleaseStore`, `ReleaseStoreAcquire`, `ReleaseAcquire`.
- Build/feature gates: `TSAN_VECTORIZE`.

## Control Flow
The methods reset clocks, take max-on-acquire merges, and support several release-store / release-acquire variants that either copy or merge state into lazily allocated destination clocks. When `TSAN_VECTORIZE` is enabled, the same logic is emitted with SSE lane-wise max and copy operations.

## Dependencies
Visible source dependencies: `"tsan_vector_clock.h"`, `"sanitizer_common/sanitizer_placement_new.h"`, `"tsan_mman.h"`. Important compile/runtime gates: `TSAN_VECTORIZE`.

## Integration Points
This file backs thread creation/join, mutex handoff, and sync-object state in `tsan_sync`. Its lazy allocation helper also couples clock lifetime to `tsan_mman` allocation APIs.

## Risks
The semantics are deceptively small but central: an incorrect merge or copy mode creates false positives or missed races globally. The vectorized and scalar paths must remain behaviorally identical despite using different instruction sets.

## Test/Build Signals
Good signals are thread-join and lock-order tests plus any benchmark or regression that toggles `TSAN_VECTORIZE`. Compile-time success also depends on the SIMD typedefs and alignment assumptions remaining valid.
