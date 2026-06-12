# Research: sources/linux/drivers/gpu/drm/vmwgfx/vmwgfx_surface.c

## Purpose
This file implements vmwgfx surface resources: legacy surfaces, guest-backed surfaces, user-visible surface handles, PRIME/reference handling, coherent backup tracking, dumb-buffer surface creation, and dirty-region synchronization from CPU/BO writes to SVGA3D surface commands.

## Important APIs/data structures
`struct vmw_user_surface` combines a `ttm_prime_object`, `struct vmw_surface`, and optional DRM master ownership. `struct vmw_surface_offset` maps face/mip levels into backup storage offsets. `struct vmw_surface_dirty` stores cached layout data and one dirty `SVGA3dBox` per subresource. `vmw_legacy_surface_func` and `vmw_gb_surface_func` define resource operations for legacy GMR-backed and MOB-backed surfaces. Public entry points include legacy and GB define/reference/destroy ioctls, `vmw_gb_surface_define()`, lookup helpers for BO-owned surfaces, and `vmw_dumb_create()`.

## Control flow
Legacy creation validates format/mip data, computes serialized backing offsets, creates a user resource, and may allocate a backup BO when MOBs are available. Legacy validation emits `SURFACE_DEFINE`; bind/unbind optionally DMA contents to or from the surface; destroy emits `SURFACE_DESTROY` and updates memory accounting. GB creation selects the correct `DEFINE_GB_SURFACE` command version based on SM4/SM4.1/SM5 features, binds a MOB with `BIND_GB_SURFACE`, optionally uploads dirty backup contents, and unbinds with readback or invalidate followed by invalid MOB binding. Extended GB ioctls validate feature bits, create or look up backup buffers, optionally enable coherent dirty tracking, publish TTM/PRIME handles, and return backup metadata. Dirty tracking maps byte ranges to texture or buffer subresource boxes and emits `DX_UPDATE_SUBRESOURCE` or `UPDATE_GB_IMAGE`.

## Dependencies
The file depends on vmwgfx BOs, resources, cursor snooping, state-object view cleanup, binding cleanup, surface-cache layout helpers, DRM dumb buffer and PRIME APIs, TTM placement/object APIs, and SVGA3D format/command definitions.

## Integration points
It is central to KMS scanout, command validation, execbuf resource lookup, cursor snooping, coherent GEM/dumb-buffer support, surface views, and GB surface sharing. `vmwgfx_stdu.c` consumes `vmw_gb_surface_define()` for intermediate scanout surfaces and dumb-buffer scanout.

## Risks
Surface size and offset calculations must match SVGA3D format rules to avoid buffer overruns or corrupted DMA. Feature-gated command versions must match host capabilities. Coherent surfaces require balanced dirty tracker allocation/release across validation failures. User-handle reference rules enforce authentication/master constraints and are security-sensitive. Destroy paths must tear down views and bindings before releasing IDs.

## Test/build signals
Build signals include vmwgfx with DRM, TTM, PRIME, and SVGA3D headers. Runtime tests should cover legacy and GB surface creation, invalid formats, array/multisample/SM feature gating, PRIME references, coherent backup buffers, dumb-buffer creation, dirty CPU writes, readback, view cleanup, and KMS scanout.
