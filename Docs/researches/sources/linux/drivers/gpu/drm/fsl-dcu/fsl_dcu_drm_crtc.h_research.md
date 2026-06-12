# Research: sources/linux/drivers/gpu/drm/fsl-dcu/fsl_dcu_drm_crtc.h

## Purpose
`fsl_dcu_drm_crtc.h` declares the CRTC creation function for the Freescale DCU DRM driver.

## Important APIs and Data Structures
- `struct fsl_dcu_drm_device` is forward-declared so callers can pass the driver-private device object.
- `fsl_dcu_drm_crtc_create(struct fsl_dcu_drm_device *fsl_dev)` initializes the CRTC and primary plane.

## Control Flow
The header has no runtime control flow. It provides the prototype used by KMS or driver initialization code to call into `fsl_dcu_drm_crtc.c`.

## Dependencies
The header depends on the full `struct fsl_dcu_drm_device` definition being available to the implementation and caller code that manipulates its fields. Include guards prevent duplicate declarations.

## Integration Points
It is the public local interface between the FSL DCU CRTC implementation and the rest of the FSL DCU DRM driver objects listed in the directory Makefile.

## Risks
The API is intentionally narrow. If future CRTC setup needs error context, multiple CRTCs, or caller-provided planes, this single function signature may need to change across local driver files.

## Test and Build Signals
Successful compilation and linkage of the FSL DCU DRM driver is the key signal. Missing or mismatched declarations would surface when building `fsl_dcu_drm_kms.o` or related setup code.
