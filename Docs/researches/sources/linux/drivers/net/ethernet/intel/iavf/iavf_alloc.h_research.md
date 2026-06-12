# Research: sources/linux/drivers/net/ethernet/intel/iavf/iavf_alloc.h

## Purpose
This header declares iavf memory allocation helpers used by low-level hardware and AdminQ code. It abstracts DMA and virtual memory allocation/free operations behind driver-specific memory types and structures.

## Important APIs/Data Structures
- Forward-declares `struct iavf_hw`.
- `enum iavf_memory_type` classifies allocation use cases, including generic virtual memory, ASQ/ARQ rings, ASQ/ARQ buffers, descriptor rings, shadow RAM, HMC backing pages, PHY register caches, and filter/list memory.
- Declared APIs are `iavf_allocate_dma_mem`, `iavf_free_dma_mem`, `iavf_allocate_virt_mem`, and `iavf_free_virt_mem`.
- The APIs operate on `struct iavf_dma_mem` and `struct iavf_virt_mem`, which are defined in the broader iavf type headers.

## Control Flow
- This header has no executable flow. Callers request typed DMA or virtual memory and free it through paired helpers.
- AdminQ allocation code uses these functions in staged allocation/unwind sequences.

## Dependencies
- Includes iavf status definitions.
- Depends on `struct iavf_dma_mem` and `struct iavf_virt_mem` definitions from included driver type headers in users.

## Integration Points
- Used heavily by `iavf_adminq.c` to allocate descriptor rings, command detail arrays, and per-descriptor DMA buffers.
- Also serves common hardware helper code that needs typed allocation accounting.

## Risks
- Allocation type values are diagnostic/organizational; incorrect type selection can make debugging memory failures harder.
- DMA allocations require correct alignment and size from callers; this header does not encode those constraints.
- Every successful allocation must be paired with the matching free helper, especially in partial-initialization unwind paths.

## Test/Build Signals
- Build verifies prototypes match their implementations elsewhere in the driver.
- Runtime validation comes from AdminQ initialization/reset/shutdown without leaks, DMA mapping errors, or use-after-free reports.
