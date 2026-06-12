# Research: sources/linux/drivers/gpu/drm/etnaviv/etnaviv_cmdbuf.h

## Purpose
This header declares the Etnaviv command-buffer structure and suballocator API used by GPU ring, submit, MMU, and diagnostic paths.

## Important APIs/Data Structures
`struct etnaviv_cmdbuf` records the suballocator pointer, suballocation offset, CPU virtual address, total size, and current user-written size. The header forward-declares IOMMU context, VRAM mapping, suballocator, and perfmon request types. It declares suballocator lifecycle, map/unmap, command-buffer init/free, and VA/PA accessor functions.

## Control Flow
The header has no executable flow beyond consumers calling the declared functions. Typical flow is create suballocator, map it into an IOMMU context, initialize one or more `etnaviv_cmdbuf` slices, emit commands into `vaddr`, submit using GPU VA, and free slices when execution no longer needs them.

## Dependencies
The header depends only on Linux integer types for declarations. Implementations depend on DMA and Etnaviv IOMMU internals.

## Integration Points
`etnaviv_drv.h`, `etnaviv_buffer.c`, `etnaviv_gem.h`, submit code, dump code, and flop-reset code all use `struct etnaviv_cmdbuf`. It is the common object that bridges CPU command emission with GPU-addressed command execution.

## Risks
The structure exposes mutable `user_size`; command emitters must maintain it consistently. The header does not encode ownership or execution lifetime, so callers must coordinate with scheduler and GPU fences before freeing buffers.

## Test/Build Signals
Build signals include consistent type declarations across command-buffer consumers. Runtime signals are indirect: successful command allocation, valid VA/PA reporting, and correct command stream sizes in submission and core dumps.
