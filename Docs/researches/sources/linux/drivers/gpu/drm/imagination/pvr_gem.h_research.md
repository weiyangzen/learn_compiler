# Research: sources/linux/drivers/gpu/drm/imagination/pvr_gem.h

## Purpose
`pvr_gem.h` defines the PowerVR-specific GEM object wrapper, internal GEM flags, common firmware BO flag presets, conversion helpers, and public memory helper APIs.

## Important APIs/data structures
The central structure is `struct pvr_gem_object`, whose first member is `struct drm_gem_shmem_object` and whose immutable `flags` field records creation/mapping options. The header defines internal flags `PVR_BO_CPU_CACHED` and `PVR_BO_FW_NO_CLEAR_ON_RESET`, firmware cached/uncached presets, undefined-mask validation constants, conversion macros between DRM/shmem/PowerVR GEM types, and refcount/size inline helpers.

## Control flow
Callers allocate objects with `pvr_gem_object_create()`, pass ownership to userspace handles with `pvr_gem_object_into_handle()`, look them up with `pvr_gem_object_from_handle()`, map/unmap them to CPU space for initialization or updates, and query DMA addresses when firmware/hardware needs bus addresses.

## Dependencies
The header depends on PowerVR heap and META constants, UAPI BO flags, DRM GEM/shmem/mm types, Linux bit and scatterlist helpers, and basic synchronization/refcount headers.

## Integration points
Firmware object management wraps `pvr_gem_object` in `struct pvr_fw_object`. VM mapping, free-list growth, HWRT setup, firmware trace buffers, and job reservation dependencies all use GEM conversion helpers from this header.

## Risks
The static assertion that `base` is at offset zero underpins all conversion macros; changing structure layout would break casts. Kernel-only flags occupy high bits reserved from UAPI, so UAPI expansion must avoid collisions. Users should not mutate `flags` after creation because cache and access semantics depend on immutability.

## Test/build signals
Build coverage catches structure layout changes, macro type mismatches, and invalid include dependencies. Runtime signals include correct refcounting through GEM get/put and expected CPU mapping/cache behavior for firmware and userspace buffers.
