# Research: sources/linux/include/linux/host1x.h

## Purpose
This header defines NVIDIA Tegra host1x client, buffer object, syncpoint, fence, channel, job, logical device, driver, and memory-context APIs.

## Important APIs/Data Structures
Key structures include `host1x_bo_cache`, `host1x_client_ops`, `host1x_client`, `host1x_bo_mapping`, `host1x_bo_ops`, `host1x_bo`, `host1x_reloc`, `host1x_job`, `host1x_driver`, `host1x_device`, and `host1x_memory_context`. APIs cover BO pin/unpin/mmap, syncpoint get/read/increment/wait/request, fences, channel request/submit, job allocation/pin/unpin, driver registration, client registration, suspend/resume, and IOMMU memory contexts.

## Control Flow
Clients register with a host1x logical device, request channels and syncpoints, pin BOs for command buffers/relocations, submit jobs, and track completion through syncpoints/fences. Device and client lifecycles include early/normal init and late/normal exit paths.

## Dependencies
It includes device, DMA direction, DMA fence, spinlock, and type headers, plus module/of/IOMMU-related types through declarations and users.

## Integration Points
Tegra DRM/display, media, and GPU engines use this as the host1x submission and synchronization contract.

## Risks
Reference counts for jobs, BOs, channels, syncpoints, and memory contexts must be exact. Firewall, stream ID, timeout recovery, and relocation handling are security-sensitive.

## Test/Build Signals
Build Tegra host1x clients with and without IOMMU. Runtime tests should submit jobs, wait on syncpoints/fences, pin/unpin BOs, exercise suspend/resume, timeouts, and client unregister paths.
