# Research: sources/linux/drivers/gpu/drm/imagination/pvr_drv.h

## Purpose
This header defines PowerVR driver identity/version constants and structured userspace object copy helpers.

## Important APIs/data structures
Constants include `PVR_DRIVER_NAME`, `PVR_DRIVER_DESC`, and driver version `1.0.0`. Function declarations expose user-object scalar and array copy helpers. Macros `PVR_UOBJ_MIN_SIZE_INTERNAL`, `PVR_UOBJ_DECL`, `PVR_UOBJ_MIN_SIZE`, `PVR_UOBJ_GET`, `PVR_UOBJ_SET`, `PVR_UOBJ_GET_ARRAY`, and `PVR_UOBJ_SET_ARRAY` provide typed minimum-size checks for UAPI-compatible structures.

## Control flow
Ioctl handlers use the macros to copy user-provided structures with version-tolerant sizes and to clear/copy extended output structures. Array helpers allocate kernel arrays from user arrays with per-element stride handling.

## Dependencies
It includes compiler attributes and the PowerVR UAPI header. The generic selection in `PVR_UOBJ_MIN_SIZE` depends on all listed UAPI types being visible.

## Integration points
`pvr_drv.c` implements the declared functions and uses the macros in device query and job-related paths. Other subsystems can reuse these helpers for UAPI object copying.

## Risks
Every compatible UAPI struct type must be listed in `PVR_UOBJ_MIN_SIZE`; missing entries cause compile errors, while wrong mandatory-field selection can break ABI compatibility checks.

## Test/build signals
Compilation validates supported UAPI types. Runtime signal is correct behavior with minimum-size and larger future-compatible user structs.
