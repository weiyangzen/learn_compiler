# Research: sources/linux/drivers/gpu/drm/tyr/file.rs

## Purpose
Defines Tyr per-open DRM file state and a device-query helper for user-visible GPU information.

## Important APIs and Data Structures
`TyrDrmFileData` implements `drm::file::DriverFile` for `TyrDrmDriver`. `TyrDrmFile` is a convenience alias. `dev_query()` copies the driver's `GpuInfo` into a caller-provided user slice.

## Control Flow
Opening a DRM file allocates pinned file data. Device query checks that the user buffer is large enough for `GpuInfo`, then writes the byte representation of the GPU info structure to user memory.

## Dependencies
Depends on Rust kernel DRM file APIs, allocator boxes, pinned init, user pointers, and local `GpuInfo`/driver types.

## Integration Points
Registered as `type File` in `TyrDrmDriver` from `driver.rs`. It reads device data initialized during platform probe.

## Risks
The query interface relies on `GpuInfo` layout compatibility and `AsBytes`. Buffer-size validation must stay aligned with the exported structure size.

## Test and Build Signals
Signals include successful DRM open, correct allocation of per-file data, and user query returning exactly the expected GPU info bytes or an error for undersized buffers.
