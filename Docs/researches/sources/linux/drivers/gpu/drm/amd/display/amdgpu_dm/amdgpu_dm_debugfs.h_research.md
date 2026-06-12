# Research: sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_debugfs.h

## Purpose

`amdgpu_dm_debugfs.h` is the small public interface for Display Manager debugfs setup. It declares the functions that other AMDGPU DM code calls to populate connector-, CRTC-, and device-level debugfs entries implemented in `amdgpu_dm_debugfs.c`.

## Important APIs/Data Structures

- `connector_debugfs_init(struct amdgpu_dm_connector *connector)` creates connector-scoped debugfs files.
- `dtn_debugfs_init(struct amdgpu_device *adev)` creates root/device-scoped Display Test Network and DM diagnostic files.
- `crtc_debugfs_init(struct drm_crtc *crtc)` creates CRTC-scoped debugfs files.

The header includes `amdgpu.h` and `amdgpu_dm.h`, so consumers receive the AMDGPU device and DM connector type definitions needed by the prototypes.

## Control Flow

There is no executable control flow in this header. Its role is compile-time coupling: DM initialization code includes it and calls the declared functions after DRM debugfs nodes for devices, connectors, or CRTCs have been established.

## Dependencies

The header depends on AMDGPU core and DM declarations. It assumes DRM types such as `struct drm_crtc` are visible through those included headers.

## Integration Points

- Device initialization integrates with `dtn_debugfs_init()`.
- Connector initialization integrates with `connector_debugfs_init()`.
- CRTC initialization integrates with `crtc_debugfs_init()`.

These functions bridge normal DM object creation with optional debugfs diagnostics.

## Risks

- The header has no `CONFIG_DEBUG_FS` stubs, so build integration must ensure callers and implementation are compiled consistently with debugfs support.
- Since the prototypes expose concrete AMDGPU DM types, the header is tightly coupled to AMDGPU DM object definitions.

## Test/Build Signals

- A successful build confirms that `amdgpu.h`, `amdgpu_dm.h`, and the implementation agree on the prototypes.
- Runtime signal is the presence of the expected debugfs files under DRM device, connector, and CRTC debugfs directories after the corresponding init functions are called.
