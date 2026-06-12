# Research: sources/linux/drivers/gpu/drm/panfrost/panfrost_dump.c

## Purpose
This file implements Panfrost GPU core dump generation for timed-out jobs. It captures selected GPU/JM/MMU registers, buffer-object contents, and a buffer-object physical-page map into a devcoredump payload consumable by Panfrost debugging tools.

## Important APIs/Data Structures
`struct panfrost_dump_iterator` tracks the dump buffer, object headers, and data cursor. The static `panfrost_dump_registers` array lists registers to capture, with per-job-slot and per-address-space offsets applied at dump time. Important APIs include `dev_coredumpv()`, `__vmalloc()`, `drm_gem_vmap()`, `drm_gem_vunmap()`, `for_each_sgtable_page()`, and Panfrost dump uAPI structures from `drm/panfrost_drm.h`.

## Control Flow
`panfrost_core_dump()` first checks the `dump_core` module parameter latch and disables further automatic dumps until rearmed. It computes total dump size from register data, headers, active BO sizes, and optional BO-map entries. It allocates vmalloc memory, writes the register header metadata, dumps registers for the job's address space and slot, reserves/writes a BO map when BOs exist, maps each job BO into CPU space, copies its contents, records IOVA and physical-page entries, writes a trailer object, and submits the final buffer through `dev_coredumpv()`.

## Dependencies
The file depends on Linux devcoredump, module parameter, vmalloc allocation, DRM GEM mapping, Panfrost job/GEM/register/device headers, and Panfrost dump uAPI formats.

## Integration Points
`panfrost_job.c` calls `panfrost_core_dump()` from the scheduler timeout path before resetting the GPU. Dump consumers use the object headers, register metadata, BO contents, and BO map to diagnose hung jobs. The module parameter `dump_core` controls whether automatic dumping is enabled.

## Risks
Dump size includes full BO contents, so large jobs can fail allocation; the code intentionally uses no-warn/no-retry allocation and fails gracefully. BOs without `sgt` or failed vmap mark individual BO dump headers invalid. Dumping only the first event avoids repeated large allocations but can hide later hangs unless rearmed. Physical page capture assumes page-size alignment and asserts that assumption.

## Test/Build Signals
Build signals include successful compilation with `WANT_DEV_COREDUMP` selected and Panfrost dump uAPI structures available. Runtime signals include a devcoredump appearing after a forced job timeout, valid register and trailer headers, valid BO-map entries for mapped BOs, and graceful warning-only behavior when dump allocation or BO mapping fails.
