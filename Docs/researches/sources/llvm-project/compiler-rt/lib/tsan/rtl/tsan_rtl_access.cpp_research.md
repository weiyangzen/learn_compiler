# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_rtl_access.cpp

## Purpose
This file implements TSan's hot memory access instrumentation paths and trace event writers. It checks reads, writes, unaligned accesses, 16-byte accesses, memory ranges, frees, resets, and imitated writes against shadow memory to detect races and use-after-free patterns.

## Important APIs/Data Structures
Key APIs are `TryTraceMemoryAccess`, `TryTraceMemoryAccessRange`, `TraceMemoryAccessRange`, `TraceFunc`, `TraceMutexLock`, `TraceMutexUnlock`, `TraceTime`, `MemoryAccess`, `MemoryAccess16`, `UnalignedMemoryAccess`, `ShadowSet`, `MemoryResetRange`, `MemoryRangeFreed`, `MemoryRangeImitateWrite`, and template `MemoryAccessRangeT`. Core data types include `ThreadState`, `FastState`, `Shadow`, `RawShadow`, `AccessType`, trace event records, and vectorized `m128` shadow loads when enabled.

## Control Flow
The scalar/vector race check first detects identical or rodata-safe accesses, then ignores if the thread ignore bit is set, traces the access, and compares current access metadata with each shadow slot. A report is issued when access ranges intersect, tids differ, both operations are not read/atomic-compatible, and the previous epoch is not happens-before in the current vector clock. Range access handles unaligned heads, aligned middle cells, and tails.

## Dependencies
The file depends on `tsan_rtl.h`, shadow encoding, trace APIs, platform address translation, and report entry points declared elsewhere. Non-Go builds include `tsan_interface.inc` here to keep instrumentation callbacks inlined.

## Integration Points
Compiler instrumentation calls these functions directly or through generated interface wrappers. Allocator/free paths use `MemoryRangeFreed` and reset helpers. Platform TLS initialization uses imitated writes. Mutex code traces lock/unlock events through helpers in this file.

## Risks
This is performance-critical and relies on leaf/tail-call structure. Incorrect shadow comparison can cause false positives or false negatives. Free markers are intentionally non-monotonic and require slot locking. Large range clearing uses mmap for middle regions, which differs on Windows.

## Test/Build Signals
Signals include data race and atomic no-race tests, unaligned and 16-byte access tests, memcpy/memset range tests, rodata access behavior, use-after-free reports, vectorized and non-vectorized builds, and performance benchmarks for instrumentation overhead.
