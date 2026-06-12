# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/crash_handler.h

## Purpose
This header exposes the GWP-ASan crash-reporting C interface for in-process signal handlers and out-of-process crash processors. It is the public diagnostic API over raw allocator state and metadata.

## Important APIs/Data Structures
The API accepts `gwp_asan::AllocatorState` and `gwp_asan::AllocationMetadata` pointers and exposes functions for ownership checks, error diagnosis, internal-crash address recovery, metadata lookup, allocation/deallocation address, size, thread IDs, and stack trace retrieval.

## Control Flow
A handler typically calls `__gwp_asan_error_is_mine()`, optionally translates an internal fault through `__gwp_asan_get_internal_crash_address()`, calls `__gwp_asan_get_metadata()`, then retrieves error, allocation, deallocation, and trace details.

## Dependencies
It depends on `gwp_asan/common.h` for shared structs and `Error`. The declarations are wrapped in `extern "C"` for stable C linkage.

## Integration Points
The POSIX optional signal handler includes this header to build human-readable reports. External crash dump consumers can use the same API shape against captured metadata, although the header notes compatibility concerns around directly dereferencing metadata.

## Risks
Functions are explicitly not thread-safe. In-process users should call `GuardedPoolAllocator::disable()` first to prevent metadata mutation during reporting. Misusing metadata pointers across version changes can corrupt interpretation.

## Test/Build Signals
The API is validated by crash handler API tests, backtrace tests, and death/recoverable tests that call through the optional signal handler.
