# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_mmu.h

## Purpose
This header declares the Panfrost MMU API used by GEM, job scheduling, file open/close, and device lifecycle code. It hides the implementation details of page tables and hardware address-space management behind a compact set of functions.

## Important APIs/Data Structures
The header forward-declares `struct panfrost_device`, `struct panfrost_gem_mapping`, `struct panfrost_file_priv`, and `struct panfrost_mmu`. It declares mapping functions, lifecycle functions, reset/suspend helpers, hardware address-space get/put, context refcount get/put, and context creation.

## Control Flow
The header has no runtime logic. Its declarations describe the MMU lifecycle: create one context for a DRM file, map GEM mappings into that context, acquire a hardware AS for job execution, release it on completion, and drop the context on file close.

## Dependencies
The header intentionally has no includes and relies on forward declarations. The implementation depends on DRM MM, IOMMU page tables, runtime PM, GEM, and register definitions.

## Integration Points
Included by `panfrost_drv.c`, `panfrost_gem.c`, `panfrost_gem_shrinker.c`, `panfrost_job.c`, and `panfrost_device.c`. It is the boundary between userspace BO/job operations and GPU-visible virtual memory.

## Risks
The API requires callers to balance `panfrost_mmu_as_get()` with `panfrost_mmu_as_put()` and context get/put calls. It also requires mappings passed to map/unmap to have valid DRM MM nodes and object state, which the header cannot enforce.

## Test/Build Signals
Signals include successful builds of all callers, runtime MMU context lifetime tests through open/close, job submission AS balance checks, and map/unmap tests that do not leak VA nodes or page-table entries.
