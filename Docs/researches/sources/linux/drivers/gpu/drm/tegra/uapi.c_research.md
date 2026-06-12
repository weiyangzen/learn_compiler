# Research: sources/linux/drivers/gpu/drm/tegra/uapi.c

## Purpose
This file implements the new Tegra DRM UAPI ioctls for channel contexts, buffer mappings, and syncpoints. It manages per-file xarrays of opened Host1x channel contexts and allocated syncpoints, maps GEM objects into engine or memory-context address spaces, and tears down all per-file resources on close.

## Important APIs/Data Structures
- `tegra_drm_ioctl_channel_open()` creates a `tegra_drm_context`, selects a client by Host1x class, gets a shared or dedicated channel, optionally allocates a Host1x memory context, assigns a UAPI context ID, and returns version/capabilities.
- `tegra_drm_ioctl_channel_close()` removes a context ID and closes the channel context.
- `tegra_drm_ioctl_channel_map()` looks up a GEM handle, chooses DMA direction from UAPI flags, pins the BO through Host1x, records IOVA bounds, and allocates a mapping ID.
- `tegra_drm_ioctl_channel_unmap()` erases a mapping ID and drops its reference.
- `tegra_drm_ioctl_syncpoint_allocate/free/wait()` manage client-managed Host1x syncpoints and wait for thresholds.
- `tegra_drm_mapping_put()` and `tegra_drm_channel_context_close()` centralize reference cleanup.

## Control Flow
File-close cleanup iterates all open contexts, releases memory contexts, drops all mapping references, destroys per-context mapping xarrays, returns Host1x channels, then drops all allocated syncpoints and destroys the file xarrays.

Channel open validates flags, allocates context memory, finds the Tegra DRM client by class, obtains a channel, optionally probes and allocates context isolation, allocates a context ID, initializes the mapping xarray, and reports cache-coherency capability. Channel close erases the context under the file lock and then performs cleanup outside the xarray.

Mapping validates flags, locks the file, finds the context, allocates mapping state, selects the memory-context device when present, looks up the GEM handle, chooses DMA direction, pins through Host1x, computes IOVA start/end, and publishes the mapping ID. Unmap erases the mapping under the lock and drops the reference. Syncpoint allocation inserts the Host1x syncpoint by hardware ID; free erases by ID; wait converts an absolute DRM timeout to jiffies and calls Host1x wait.

## Dependencies
The file depends on Tegra DRM client lists, local GEM lookup, Host1x channel/syncpoint/memory-context/BO APIs, DRM file/device structures, DRM timeout conversion, Linux xarray and kref lifetime helpers, IOMMU detection, DMA attributes, and the UAPI structs defined in DRM Tegra headers.

## Integration Points
`submit.c` consumes contexts, mappings, and syncpoints created here. Engine drivers such as VIC expose Tegra DRM clients that can be opened by Host1x class. GEM objects supplied by userspace are converted into Host1x BO mappings for later relocation and job submission. Per-file close hooks call `tegra_drm_uapi_close_file()` to prevent resources outliving the DRM file.

## Risks
Context, mapping, and syncpoint lifetime depends on xarray mutation under `fpriv->lock`; any future lockless lookup must preserve reference acquisition. Syncpoint allocation inserts by hardware syncpoint ID rather than an abstract allocated index, so ID collisions or stale userspace IDs are rejected by xarray insertion/erase behavior. Direction flags invert from CPU naming to DMA direction semantics (`READ` maps as `DMA_TO_DEVICE`, `WRITE` as `DMA_FROM_DEVICE`), which can be easy to misuse. Memory-context allocation falls back only for `-EOPNOTSUPP`; other errors abort open. Mapping `iova_end` is computed from GEM size and should stay aligned with relocation bounds in submit code.

## Test/Build Signals
Build signals include compatibility with Host1x memory-context and BO pinning APIs. Runtime signals include successful open/map/submit/unmap/close sequences, cache-coherent capability reporting on coherent devices, correct rejection of invalid flags/context IDs/mapping IDs/syncpoint IDs, balanced Host1x channel and syncpoint references, and clean `tegra_drm_uapi_close_file()` cleanup after process exit.
