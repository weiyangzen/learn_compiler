# Research: sources/linux/include/trace/events/cma.h

## Purpose
This header defines the `cma` trace system for Contiguous Memory Allocator activity. It records allocation start, allocation finish, allocation busy retries, and releases.

## Important APIs/Data Structures
Tracepoints are `cma_release`, `cma_alloc_start`, `cma_alloc_finish`, and `cma_alloc_busy_retry`. They record region name, PFN, page pointer, page count, available/total counts, alignment, and allocation error number.

## Control Flow
CMA code emits start events before attempting an allocation, busy retry events when a candidate range is occupied, finish events with PFN/page/error status, and release events when pages return to the CMA area. Fast assignments copy the region name and scalar allocation state.

## Dependencies
It includes `linux/types.h` and `linux/tracepoint.h`, and uses `struct page` pointers supplied by CMA code.

## Integration Points
The generated `cma:*` events integrate with memory allocation diagnostics, especially for drivers requiring physically contiguous memory.

## Risks
High-frequency allocation retry tracing can add overhead. Page pointers and PFNs are low-level memory details and should be interpreted only with matching kernel context.

## Test/Build Signals
Signals include generated CMA event formats, trace output for successful and failed allocations, visible busy-retry events under fragmentation, and matching release counts for previously allocated ranges.
