# Research: sources/linux/drivers/gpu/host1x/context.c

## Purpose
Implements per-process host1x memory-context devices for IOMMU-backed address-space isolation on platforms that describe an `iommu-map`.

## Important APIs/data structures
`host1x_memory_context_list_init/free()`, `host1x_memory_context_alloc()`, `host1x_memory_context_get()`, and `host1x_memory_context_put()` manage `struct host1x_memory_context_list` and `struct host1x_memory_context` instances.

## Control flow
Initialization counts `iommu-map` entries, creates synthetic context devices on the host1x context bus, configures DMA/IOMMU state with a 38-bit mask, and records stream IDs. Allocation finds a context on the same IOMMU device, reuses one already owned by the PID, or assigns a free context. Put drops the refcount and owner PID under the list lock.

## Dependencies
Depends on OF/IOMMU helpers, device core registration, PID references, refcounting, and `tegra_dev_iommu_get_stream_id()`.

## Integration points
The selected memory context feeds `channel_hw.c` when programming stream IDs for HOST1X_HW >= 6 submissions. `dev.c` initializes and frees the list during probe/remove.

## Risks
Device registration failure requires unregistering already-created context devices. Context allocation assumes comparable IOMMU devices and fails probing if context devices exist without IOMMU mapping.

## Test/build signals
Probe failures log missing IOMMU or context device registration errors. Runtime signals include successful per-PID context reuse and correct stream ID selection in channel submits.
