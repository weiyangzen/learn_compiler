# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_vector_clock.h

## Purpose
This header declares TSan's fixed-size vector clock abstraction for tracking epochs per thread slot.

## Important APIs/data structures
`VectorClock` owns `Epoch clk_[kThreadSlotCount]` with vector alignment. It exposes `Get`, `Set`, `Reset`, `Acquire`, `Release`, `ReleaseStore`, `ReleaseStoreAcquire`, `ReleaseAcquire`, and assignment.

## Control flow
Callers read and monotonically update individual slot epochs with `Get`/`Set`; synchronization operations merge or publish whole clocks through the release/acquire methods. `Set` debug-checks monotonicity.

## Dependencies
It depends on `tsan_defs.h` for `Epoch`, `Sid`, slot count, and alignment macros.

## Integration points
Included by `tsan_sync.h`, thread lifecycle code, and vector clock unit tests. It is the common representation for both thread clocks and sync-object clocks.

## Risks
The clock is fixed-size and copied frequently; performance and alignment matter. `Set` assumes epochs never decrease, so callers implementing reset or slot reuse must use the dedicated reset flow.

## Test/build signals
`tsan_vector_clock_test.cpp` validates core operations. SIMD and non-SIMD builds validate both implementation paths.
