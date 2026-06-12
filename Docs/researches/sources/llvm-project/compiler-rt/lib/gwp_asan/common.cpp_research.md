# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/common.cpp

## Purpose
This file implements shared allocator/crash-handler metadata operations for GWP-ASan. It turns error enums into strings, records allocation and deallocation metadata, compresses backtraces, and computes guarded-pool address relationships.

## Important APIs/Data Structures
It implements `ErrorToString`, `AllocationMetadata::RecordAllocation`, `RecordDeallocation`, `CallSiteInfo::RecordBacktrace`, and `AllocatorState` helpers such as `maximumAllocationSize`, `slotToAddr`, `isGuardPage`, `getNearestSlot`, and `internallyDetectedErrorFaultAddress`.

## Control Flow
Allocation recording stores address, requested size, allocation thread ID, and clears deallocation state. Deallocation recording marks the object freed and captures the freeing thread. Backtrace recording calls an optional callback, clamps length, and packs frames. Address helpers map pool offsets to slots and classify guard pages.

## Dependencies
The implementation depends on `common.h`, `stack_trace_compressor.h`, `assert`, the platform `getThreadID()`, and the callback type from `options.h`.

## Integration Points
`GuardedPoolAllocator` writes this metadata during allocation/deallocation, while `crash_handler.cpp` reads it to diagnose crashes and expose traces. Offline crash handlers rely on the stable layout declared in `common.h`.

## Risks
Slot arithmetic assumes page size and slot layout invariants. `getNearestSlot` is used for fault attribution, so rounding mistakes can misdiagnose overflows/underflows. Metadata layout changes require version updates and static-assert maintenance in the header.

## Test/Build Signals
Coverage comes through allocator, backtrace, crash-handler, and compression unit tests. Build failures would usually come from mismatched metadata declarations or unsupported architecture layout assertions in `common.h`.
