# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_plane.h

## Purpose
This header declares the fsl-dcu plane initialization and primary-plane creation routines.

## Important APIs/Data Structures
It exports `fsl_dcu_drm_init_planes(struct drm_device *dev)` and `fsl_dcu_drm_primary_create_plane(struct drm_device *dev)`. No private structures are defined in this file.

## Control Flow
There is no runtime logic in the header. The declarations allow the driver resume path and CRTC creation path to call into the plane implementation.

## Dependencies
The declarations require DRM device and plane types from the including compilation unit. The header is guarded by `__FSL_DCU_DRM_PLANE_H__`.

## Integration Points
Included by the driver-private header, which makes the plane functions visible to other fsl-dcu modules. `fsl_dcu_drm_init_planes()` integrates with suspend/resume recovery; `fsl_dcu_drm_primary_create_plane()` integrates with CRTC setup.

## Risks
The header does not include DRM type headers directly, so it depends on include order or forward declarations from including files. Any change in plane ownership or multi-plane support will need additional declarations here.

## Test/Build Signals
Build signal is successful compilation of driver, CRTC, and plane files. Runtime signal is successful primary plane creation and register reset during resume.
