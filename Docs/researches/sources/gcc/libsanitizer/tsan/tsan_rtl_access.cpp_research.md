# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_access.cpp

## Purpose
This file implements TSan's hottest runtime paths: memory-access recording, race checking against shadow memory, special handling for 16-byte and unaligned accesses, range operations, and shadow updates for alloc/free/reset events.

## Important APIs/data structures
- Trace writers include `TryTraceMemoryAccess`, `TryTraceMemoryAccessRange`, `TraceMemoryAccessRange`, `TraceFunc`, `TraceMutexLock`, `TraceMutexUnlock`, and `TraceTime`.
- Race handling centers on `DoReportRace`, `ContainsSameAccess`, `CheckRaces`, and the vectorized helper `DoReportRaceV`.
- Public entry points are `MemoryAccess`, `MemoryAccess16`, `UnalignedMemoryAccess`, and `MemoryAccessRangeT<is_read>`.
- Shadow helpers include `ShadowSet`, `MemoryRangeSet`, `MemoryResetRange`, `MemoryRangeFreed`, `MemoryRangeImitateWrite`, and `MemoryRangeImitateWriteOrResetRange`.
- The file depends heavily on `Shadow`, `RawShadow`, `FastState`, `EventAccess*` trace records, `kShadowCnt`, and `MemToShadow`.

## Control flow
For a normal access, `MemoryAccess` computes the shadow address, synthesizes the current `Shadow` value from thread fast state and access metadata, checks for a same-access fast path, optionally traces the access, and then calls `CheckRaces` to compare against the shadow slots. If tracing runs out of room, the `TraceRestart*` slow path switches trace parts and re-enters the callback so the hot wrapper remains leaf-like. Range, 16-byte, and unaligned accesses follow the same broad shape but split the operation across multiple shadow cells. Free/reset/write-imitation helpers update shadow state directly and use tracing to preserve reportability.

## Dependencies
The file depends entirely on core runtime abstractions from `tsan_rtl.h`, including clocks, tracing, slot locking expectations, shadow encoding, and report dispatch. Vectorized paths also depend on SSE intrinsics selected through build configuration.

## Integration points
Compiler-inserted instrumentation and interceptor code call these entry points for every observed memory access. `tsan_interface.inc` is included at the end of the file so public ABI wrappers can inline into the implementation. Race reports produced here are handed off to report-building logic declared in `tsan_rtl.h` and rendered in `tsan_report.cpp`.

## Risks
This code is the core correctness/performance tradeoff of TSan. Any mistake in shadow encoding comparisons, happens-before checks, vectorized masking, or shadow reset semantics can create widespread false positives or false negatives. The free-memory path is especially delicate because it deliberately treats freed shadow as non-monotonic and requires the slot to stay locked to avoid stale-free false reports.

## Test/build signals
The file is full of `ALWAYS_INLINE`, `NOINLINE`, and `USED` annotations, which is a strong signal that code shape matters for correctness and speed. `TSAN_VECTORIZE` splits scalar and SIMD implementations, and `SANITIZER_APPLE`, `SANITIZER_GO`, and `SANITIZER_WINDOWS` alter behavior on important paths. Numerous `DCHECK`s and debug prints also provide strong internal validation signals in debug builds.
