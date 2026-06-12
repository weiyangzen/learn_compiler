# Research: sources/linux/drivers/gpu/drm/sysfb/drm_sysfb.c

## Purpose
This file provides small shared input-validation and pixel-format lookup helpers for DRM sysfb drivers.

## Important APIs/Data Structures
Exported functions are `drm_sysfb_get_validated_int()`, `drm_sysfb_get_validated_int0()`, and `drm_sysfb_get_format()`. `struct drm_sysfb_format` pairs a generic `struct pixel_format` with a DRM fourcc.

## Control Flow
Integer helpers reject values above both the caller-provided maximum and `INT_MAX`; the `int0` variant also rejects zero. Format lookup scans the provided table for `pixel_format_equal()` and returns the corresponding `drm_format_info()`, warning when no match exists.

## Dependencies
It depends on DRM logging, `video/pixel_format.h`, `drm_format_info()`, and kernel min/max/limits helpers. Symbols are exported for use by loadable concrete sysfb drivers.

## Integration Points
Coreboot, EFI, VESA, Open Firmware, and simple framebuffer drivers call these helpers while converting firmware data into validated DRM mode and framebuffer settings.

## Risks
The helpers only validate numeric range and exact pixel-format equality; callers remain responsible for resource bounds, size multiplication overflow, and hardware-specific constraints. Returning `int` from `u64` input is safe only after validation.

## Test/Build Signals
Build signals are module linkage for all sysfb users. Runtime signals are warnings for invalid firmware dimensions or unknown pixel formats during probe.
