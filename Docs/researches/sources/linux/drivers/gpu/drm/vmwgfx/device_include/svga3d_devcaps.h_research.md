# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_devcaps.h

## Purpose
This header defines SVGA3D hardware version and device capability indices used to query VMware virtual GPU features and per-format support.

## Important APIs/data structures
- `SVGA3D_MAKE_HWVERSION()`, `SVGA3D_MAJOR_HWVERSION()`, and `SVGA3D_MINOR_HWVERSION()` encode and decode hardware versions.
- `SVGA3dHardwareVersion` enumerates historical and current SVGA3D hardware versions.
- `SVGA3dDevCapIndex` and many `SVGA3D_DEVCAP_*` macros identify capability registers, limits, shader support, format support, multisampling, logic ops, SM4/SM5, and GL43.
- `SVGA3D_DXFMT_*` flags describe supported operations for DX formats.
- `SVGA3dDevCapResult` is a union for bool, unsigned, signed, and float capability values.

## Control flow
There is no executable flow. Callers provide a devcap index to the device capability query path and interpret the returned `SVGA3dDevCapResult` according to the specific index.

## Dependencies
The header depends on `svga3d_types.h` for `SVGA3dBool`, integer aliases, and format-related types.

## Integration points
vmwgfx device capability discovery uses these constants to decide which command families, shader models, surface formats, multisample modes, and memory limits to expose to DRM and userspace.

## Risks
Capability indices are ABI constants and must remain stable. Many indices are format-specific, so mismatches between `SVGA3D_DEVCAP_DXFMT_*`, `SVGA3dSurfaceFormat`, and surface descriptor tables can expose unsupported formats or hide supported ones.

## Test/build signals
Build signals include successful inclusion through `svga3d_reg.h`. Runtime signals include expected capability query results, correct feature gating for DX/SM/GL support, and format tests that match `SVGA3D_DXFMT_SUPPORTED` and related flags.
