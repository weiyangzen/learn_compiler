# Research: sources/linux/drivers/infiniband/sw/rdmavt/mmap.h

## Purpose
This header declares rdmavt mmap setup, mapping, release, creation, and update helpers for user-visible vmalloc objects.

## Important APIs/Data Structures
It declares `rvt_mmap_init()`, `rvt_release_mmap_info()`, `rvt_mmap()`, `rvt_create_mmap_info()`, and `rvt_update_mmap_info()`. It includes `rdma/rdma_vt.h` for `struct rvt_dev_info` and `struct rvt_mmap_info`.

## Control Flow
There is no runtime flow in the header. The declared functions are called during device initialization, user mmap operations, object creation, resizing, and kref release.

## Dependencies
It depends on RDMA VT structures, Linux VMA types through included headers, and uverbs user context types.

## Integration Points
CQ creation/resizing and rdmavt device mmap registration use these declarations. Low-level drivers can coexist through reserved offset delegation in the implementation.

## Risks
Consumers must pair `rvt_create_mmap_info()` and kref release correctly; the header does not encode ownership, so misuse can leak or prematurely free mapped objects.

## Test/Build Signals
Compile-time checks validate mmap callback signatures. Runtime signals should include correct mapping lifecycle and release behavior for user CQs.
