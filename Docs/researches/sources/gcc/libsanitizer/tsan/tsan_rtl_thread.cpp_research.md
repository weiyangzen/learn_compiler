# Research: sources/gcc/libsanitizer/tsan/tsan_rtl_thread.cpp

## Purpose
Owns ThreadSanitizer thread and fiber lifecycle state, including creation/join synchronization, stack/TLS shadow setup, leak reporting, and teardown of per-thread trace state.

## Important APIs/Data Structures
- Key types: `ThreadLeak`, `OnCreatedArgs`, `OnStartedArgs`, `ConsumeThreadContext`, `JoinArg`.
- Key APIs/symbols: `ThreadContext`, `OnReset`, `CollectThreadLeaks`, `ReportIgnoresEnabled`, `ThreadCheckIgnore`, `ThreadFinalize`, `ThreadCount`, `ThreadCreate`, `OnCreated`, `ThreadStart`, `OnStarted`, `common_flags`, and 14 more.
- Build/feature gates: `SANITIZER_GO`, `SANITIZER_APPLE`, `SANITIZER_ANDROID`.

## Control Flow
The flow starts with `ThreadCreate`, transfers parent vector-clock state through `ThreadContext::OnCreated`, initializes stack/TLS ranges in `ThreadStart`, and flushes synchronization state back into the registry during `ThreadFinish` and `ThreadJoin`. Separate fiber helpers reuse the same machinery while switching logical execution between `ThreadState` objects.

## Dependencies
Visible source dependencies: `"sanitizer_common/sanitizer_placement_new.h"`, `"tsan_rtl.h"`, `"tsan_mman.h"`, `"tsan_platform.h"`, `"tsan_report.h"`, `"tsan_sync.h"`. Important compile/runtime gates: `SANITIZER_GO`, `SANITIZER_APPLE`, `SANITIZER_ANDROID`.

## Integration Points
This file bridges `thread_registry`, `tsan_sync`, trace recycling, shadow-memory cleanup, and platform-specific stack/TLS discovery. Its leak finalization path also feeds directly into `tsan_rtl_report.cpp`.

## Risks
Ordering bugs here can lose happens-before edges, double-free per-thread sync clocks, or leave stale trace parts visible to replay. The ignore-state checks are also intentionally fatal because an unfinished ignore region would silently corrupt subsequent race reporting.

## Test/Build Signals
Signals come from thread lifecycle tests: join/detach semantics, thread-leak diagnostics, fiber switching, and platform-specific stack/TLS initialization. Architecture-independent compile success depends on `ThreadContext` and `ThreadState` layout staying consistent with the registry and trace code.
