# Research: sources/linux/drivers/gpu/drm/tidss/tidss_kms.h

## Purpose
Declares the TIDSS KMS initialization function.

## Important APIs/Data Structures
The sole public API is `tidss_modeset_init(struct tidss_device *tidss)`.

## Control Flow
No runtime flow exists in the header. The platform probe invokes the declared function once DISPC and OLDI setup are complete.

## Dependencies
Forward-declares `struct tidss_device`; implementation depends on DRM mode config and TIDSS component APIs.

## Integration Points
Links `tidss_drv.c` probe to the KMS object creation code in `tidss_kms.c`.

## Risks
The narrow API means all KMS initialization errors propagate through a single return value; callers must handle probe deferral and cleanup correctly.

## Test/Build Signals
Compile validates the declaration. Runtime success is visible as populated DRM mode config, vblank setup, and registered connectors.
