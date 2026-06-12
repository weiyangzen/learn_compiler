# Research: sources/linux/drivers/gpu/drm/drm_color_mgmt.c

## Purpose

This file implements DRM CRTC and plane color-management helpers. It exposes CRTC degamma, CTM, gamma, and legacy gamma handling; creates plane color encoding/range properties; validates LUT blobs; and provides helper routines for programming common gamma ramps and palettes.

## Important APIs/Data Structures

- CRTC property setup APIs are `drm_crtc_enable_color_mgmt()` and `drm_mode_crtc_set_gamma_size()`.
- Legacy userspace ioctls are implemented by `drm_mode_gamma_set_ioctl()` and `drm_mode_gamma_get_ioctl()`.
- Conversion helper `drm_color_ctm_s31_32_to_qm_n()` converts sign-magnitude S31.32 CTM values to signed Qm.n.
- Plane property setup uses `drm_plane_create_color_properties()` with `enum drm_color_encoding` and `enum drm_color_range` bitmasks.
- LUT validators are `drm_color_lut_check()` for `struct drm_color_lut` and `drm_color_lut32_check()` for `struct drm_color_lut32`.
- Gamma and palette programming helpers include `drm_crtc_load_gamma_888()`, `drm_crtc_load_gamma_565_from_888()`, `drm_crtc_load_gamma_555_from_888()`, fill helpers for RGB888/RGB565/RGB555, and palette helpers for C8/RGB332.

## Control Flow

- `drm_crtc_enable_color_mgmt()` conditionally attaches degamma LUT, CTM, gamma LUT, and size properties to a CRTC based on driver-provided capabilities.
- `drm_mode_crtc_set_gamma_size()` allocates `crtc->gamma_store` as contiguous red, green, and blue arrays and initializes each to an identity ramp.
- Legacy gamma set validates modeset support, CRTC existence, gamma support, and size; copies red/green/blue arrays from userspace; then calls `drm_crtc_legacy_gamma_set()`.
- `drm_crtc_legacy_gamma_set()` either delegates to a driver `gamma_set()` hook or creates a LUT blob, gets an atomic CRTC state, replaces gamma or degamma blobs, clears CTM, marks color management changed, and commits atomically.
- Legacy gamma get copies the current `gamma_store` arrays back to userspace under the CRTC mutex.
- `drm_plane_create_color_properties()` validates supported/default encoding and range bitmasks, builds enum property lists, attaches properties to the plane, and initializes plane state defaults.
- LUT validators iterate entries and enforce requested equal-channel and non-decreasing constraints.
- Load/fill helpers translate 8-bit, 5-bit, 6-bit, and palette-indexed ramps into 16-bit hardware callback values.

## Dependencies

- DRM atomic, property blob, CRTC, plane, device, driver, and uaccess APIs.
- Global mode-config color properties such as `degamma_lut_property`, `ctm_property`, and `gamma_lut_property` must already exist.
- KUnit visibility support is used for selected name helpers.

## Integration Points

- DRM drivers call setup helpers during CRTC and plane initialization to expose color capabilities to userspace.
- Atomic drivers consume color blobs through `struct drm_crtc_state` and plane color defaults through `struct drm_plane_state`.
- Legacy Xorg-style gamma userspace reaches this file through the gamma set/get ioctls.
- Hardware drivers can use the gamma/palette load and fill helpers to translate DRM LUT formats into device-specific register programming callbacks.

## Risks

- Legacy gamma and atomic color properties alias each other. A legacy set clears CTM and either gamma or degamma state, which can surprise mixed legacy/atomic users.
- LUT blob validation only checks requested generic constraints; drivers remain responsible for hardware-specific size, precision, and interpolation requirements.
- `drm_mode_gamma_get_ioctl()` assumes `gamma_store` is valid for the requested CRTC size; setup must have succeeded earlier.
- Bitmask validation in plane color properties rejects unknown enum bits and missing defaults, so drivers must keep supported masks aligned with DRM enum values.
- Gamma/palette conversion helpers embed exact bit-expansion formulas; incorrect use with the wrong hardware format will program wrong color ramps.

## Test/Build Signals

- Build signals include exported color-management helpers and KUnit-visible name helpers.
- Runtime signals include CRTC properties `DEGAMMA_LUT`, `DEGAMMA_LUT_SIZE`, `CTM`, `GAMMA_LUT`, `GAMMA_LUT_SIZE`, and plane properties `COLOR_ENCODING` and `COLOR_RANGE`.
- Tests should cover gamma-size allocation, legacy gamma set/get copy failures, atomic blob replacement, invalid color encoding/range masks, LUT equality/non-decreasing failures, and CTM conversion clamping.
