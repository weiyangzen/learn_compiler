# Research: sources/llvm-project/compiler-rt/lib/lsan/lsan_common.cpp

## Purpose
Implements LeakSanitizer's platform-independent leak check engine. It owns global leak-check synchronization, suppression parsing, pointer scanning, chunk classification, leak aggregation, report printing, and the public C entry points for ignoring objects, root regions, and explicit leak checks.

## Important APIs/Data Structures
Important APIs and structures include `Flags lsan_flags`, `LeakSuppressionContext`, `Frontier`, `RootRegions`, `ScanRangeForPointers`, `ScanGlobalRange`, `ScanRootRegions`, `DoLeakCheck`, `DoRecoverableLeakCheck`, `LeakReport`, and the exported `__lsan_*` functions. `LsanMetadata`, allocator callbacks, `StackDepot`, and `SuppressionContext` are the key cross-file abstractions.

## Control Flow
The core flow initializes suppressions when leak detection is enabled, stops the world via `LockStuffAndStopTheWorld`, scans globals, stacks, registers, TLS, root regions, ignored chunks, and platform-specific allocations into a frontier, flood-fills reachable heap chunks, marks indirect leaks, collects leaked chunks, applies suppressions, and prints reports. Suppression reruns can repeat the classification loop so newly suppressed direct leaks do not keep indirect leaks reportable.

## Dependencies
Depends on sanitizer_common for flags, reports, module maps, stack depot, suppressions, stop-the-world state, TLS dynamic vector helpers, thread registry data, and memory map iteration. It depends on LSan allocator and thread hooks through declarations in `lsan_common.h` rather than concrete allocator headers.

## Integration Points
Integrates with platform files through `ProcessGlobalRegions`, `ProcessPlatformSpecificAllocations`, `LockStuffAndStopTheWorld`, `HandleLeaks`, and `GetLinker`; with allocator code through `ForEachChunk`, `PointsIntoChunk`, `LsanMetadata`, and locking wrappers; and with user code through `__lsan_ignore_object`, root-region registration, `__lsan_disable`, `__lsan_enable`, and explicit leak-check calls.

## Risks
Risks center on false positives or negatives from conservative pointer scanning, stale thread or TLS ranges, poisoned-memory filtering, platform linker allocation suppressions, root-region registration mismatches, and stop-the-world failures. The root-region map is protected by `global_mutex`; missing that lock would race `IgnoreObject` and leak checks.

## Test/Build Signals
Build signals include the `CAN_SANITIZE_LEAKS` compile gate and no-op stubs when leaks are unsupported. Test signals should exercise suppression reruns, indirect leak handling, root regions, ignored objects, unaligned pointer scanning, `thread_suspend_fail` modes, and exported recoverable versus terminal leak-check behavior.

