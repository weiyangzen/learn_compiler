# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/crash_handler.cpp

## Purpose
This file implements GWP-ASan's C crash-diagnosis API. It lets signal handlers and external crash processors decide whether a fault belongs to GWP-ASan, classify the error, retrieve responsible allocation metadata, and decompress allocation/deallocation traces.

## Important APIs/Data Structures
Implemented APIs include `__gwp_asan_error_is_mine`, `__gwp_asan_diagnose_error`, `__gwp_asan_get_internal_crash_address`, `__gwp_asan_get_metadata`, allocation address/size/thread accessors, deallocation accessors, and trace retrieval functions.

## Control Flow
Fault ownership first checks internally detected allocator failures, then guarded-pool address bounds. Diagnosis prefers explicit `State->FailureType`, then use-after-free metadata, then guard-page overflow/underflow classification. Trace accessors unpack compressed stack frames into caller-provided buffers and return the full available frame count.

## Dependencies
It depends on `common.h`, `stack_trace_compressor.h`, C assertions, integer types, and `memcpy`. It mirrors allocator-side address-to-metadata logic through `AllocatorState::getNearestSlot`.

## Integration Points
`optional/segv_handler_posix.cpp` calls these APIs to print reports. Allocators and out-of-process tools can use the same C ABI to inspect raw `AllocatorState` and `AllocationMetadata` regions.

## Risks
The API assumes non-null state and valid metadata arrays. Races are possible if an in-process handler reads metadata without first disabling the allocator, which the header explicitly warns about. Guard-page-only diagnosis cannot catch in-bounds overflows that do not fault.

## Test/Build Signals
`tests/crash_handler_api.cpp`, `tests/backtrace.cpp`, `tests/basic.cpp`, and recoverable signal tests exercise ownership, classification, metadata retrieval, and trace decompression.
