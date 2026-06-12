# Research: sources/linux/drivers/gpu/drm/xe/xe_drm_ras.h

## Purpose
`xe_drm_ras.h` declares the Xe DRM RAS initialization entry point and a helper macro for iterating supported RAS severities.

## Important APIs/data structures
The API is `int xe_drm_ras_init(struct xe_device *xe)`. The macro `for_each_error_severity(i)` iterates from zero to `DRM_XE_RAS_ERR_SEV_MAX - 1`. `struct xe_device` is forward-declared.

## Control flow
There is no executable runtime flow in this header. The iteration macro standardizes loops over RAS severities in the implementation.

## Dependencies
The macro depends on `DRM_XE_RAS_ERR_SEV_MAX` from the DRM Xe UAPI being visible to translation units that include this header directly or indirectly.

## Integration points
Probe/setup code uses `xe_drm_ras_init()`. The implementation uses `for_each_error_severity()` to register and unregister one DRM RAS node per severity.

## Risks
If UAPI severity values change, all loops using the macro automatically widen, but corresponding name arrays and allocation logic must remain synchronized.

## Test/build signals
Build coverage confirms the severity constants are available. Runtime coverage is node registration for all severities during `xe_drm_ras_init()`.
