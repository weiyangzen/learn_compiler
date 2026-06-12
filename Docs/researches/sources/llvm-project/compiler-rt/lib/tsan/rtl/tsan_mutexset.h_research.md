# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_mutexset.h

## Purpose
This header declares `MutexSet`, a fixed-size container for mutexes held by a thread, and `DynamicMutexSet`, a heap-backed wrapper for temporary sets. It documents the limited-capacity design used by TSan's mutex reporting path.

## Important APIs/Data Structures
`MutexSet::kMaxSize` is 16. `MutexSet::Desc` contains `addr`, `stack_id`, `seq`, `count`, and `write`. Public methods include construction, `Reset`, `AddAddr`, `DelAddr`, `Size`, and `Get`. `DynamicMutexSet` owns a `MutexSet *`, exposes pointer-like access, and deletes copy operations. Under `SANITIZER_GO`, all methods are no-ops and `DynamicMutexSet` points at an embedded set.

## Control Flow
The header contains simple `Desc` constructors/assignment that copy or zero memory using internal helpers. In Go builds, inline no-op implementations return empty state because Go mutexes are modeled differently and can be unlocked by a different goroutine.

## Dependencies
It includes `tsan_defs.h` for `uptr`, `u32`, `StackID`, sanitizer platform macros, and internal memory helpers. Non-Go method bodies are implemented in `tsan_mutexset.cpp`.

## Integration Points
`ThreadState` uses this type to remember held mutexes. Report generation and annotation checks query it to show mutex context or detect invalid contexts. Mutex lock/unlock routines update it as synchronization state changes.

## Risks
The fixed-size cap is a deliberate precision tradeoff. Header-only no-op Go behavior must stay consistent with the Go runtime's separate synchronization model. Changing `Desc` layout can affect report serialization or code assuming cheap copying.

## Test/Build Signals
Build signals include both normal and `SANITIZER_GO` configurations. Runtime tests should validate held mutex reporting, overflow behavior, recursive counts, and no-op behavior in Go-specific builds.
