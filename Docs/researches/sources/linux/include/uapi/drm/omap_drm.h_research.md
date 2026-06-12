# Research: sources/linux/include/uapi/drm/omap_drm.h

## Purpose

`omap_drm.h` defines the DRM userspace ABI for TI OMAP display/GEM buffer management. It exposes chipset parameter access, OMAP-specific GEM allocation, CPU access preparation/finalization, and GEM metadata query. The header is small and includes an explicit reminder that structure modifications are subject to backward-compatibility constraints.

## Important APIs and Data Structures

`OMAP_PARAM_CHIPSET_ID` is the defined parameter selector, carried by `struct drm_omap_param` for get/set operations. GEM allocation uses OMAP buffer flags: `OMAP_BO_SCANOUT` for DSS-consumable scanout buffers, cache mode flags (`CACHED`, `WC`, `UNCACHED`), and TILER layout flags for 8-, 16-, or 32-bit containers.

`union omap_gem_size` represents either a raw byte size for non-tiled formats or width/height dimensions for tiled formats. `struct drm_omap_gem_new` combines that size union with flags and returns a GEM handle. CPU access structures `drm_omap_gem_cpu_prep` and `drm_omap_gem_cpu_fini` use `enum omap_gem_op` flags for read/write access; both ioctls are marked deprecated. `struct drm_omap_gem_info` returns the mmap offset and virtual mmap size for a handle, with a note that tiled buffers can have a virtual size that differs from physical backing size.

The ioctl set includes get/set param, GEM new, deprecated CPU prep/fini, and GEM info. `DRM_OMAP_NUM_IOCTLS` documents the command count.

## Control Flow

A userspace component queries chipset ID, creates GEM buffers with scanout/cache/tiled flags, obtains mmap information with `GEM_INFO`, and passes scanout-capable buffers to display paths through broader DRM/KMS mechanisms. For legacy CPU access paths, userspace could call CPU_PREP before reading or writing and CPU_FINI afterward, but these ioctls are deprecated and should not be expanded as new design surface.

For tiled buffers, userspace supplies dimensions through the tiled size union and must use the returned virtual mmap size rather than assuming the physical backing size is the correct CPU mapping length.

## Dependencies

The header includes `drm.h` and depends on DRM GEM handles and mmap offsets. The scanout flag integrates with OMAP DSS display consumption. TILER flags depend on OMAP hardware tiled-memory layout. Generic DRM GEM ioctls outside this header likely handle handle close, prime sharing, and common object lifetime.

## Integration Points

The main integrations are OMAP display userspace, legacy graphics stacks, and KMS scanout paths. `OMAP_BO_SCANOUT` marks buffers suitable for display controller consumption. TILER flags connect buffer allocation with hardware layout requirements. `GEM_INFO` provides the mmap offset and virtual size needed by CPU-side mapping code and userspace buffer managers.

## Risks

The size union can be misinterpreted: non-tiled callers must use bytes, while tiled callers must use width and height. Cache-mode and tiled flags share a bitfield, so masks must be applied correctly. CPU_PREP and CPU_FINI are deprecated, so new consumers should not depend on them unless maintaining old userspace. Tiled buffer virtual size can differ from physical backing, creating mmap length hazards. As with all UAPI headers, padding and unused fields must remain zero, and existing struct layout must not be reordered.

## Test and Build Signals

Build signals are successful UAPI export and compilation by C/C++ userspace. Runtime tests should cover chipset getparam, GEM creation for linear and tiled sizes, scanout-flag allocation where supported, GEM info offset and size reporting, and mmap using the returned virtual size. Legacy compatibility tests may exercise CPU_PREP/FINI read/write operations. Negative tests should cover invalid flag combinations, nonzero padding, unsupported tiled container modes, invalid handles, and misuse of byte size versus tiled dimensions.
