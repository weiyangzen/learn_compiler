# Research: sources/linux/drivers/gpu/drm/radeon/radeon_mode.h

## Purpose
This header defines the Radeon display-mode shared data model and declares display helper APIs. It is the central contract between connector discovery, encoders, CRTCs, I2C/DDC, DP, AtomBIOS/COMBIOS setup, framebuffer, TV, and vblank/flip handling.

## Important APIs/data structures
- Container macros: `to_radeon_crtc()`, `to_radeon_connector()`, and `to_radeon_encoder()`.
- Display limits and enums for RMX, TV standards, underscan, HPD ids, CSC, connector tables, DVO chips, audio, and dithering.
- Core structs: `radeon_i2c_bus_rec`, `radeon_i2c_chan`, `radeon_mode_info`, `radeon_crtc`, `radeon_encoder`, `radeon_connector`, `radeon_router`, `radeon_tv_regs`, and Atom clock/memory/voltage table structs.
- Function declarations for connector creation, encoder setup, I2C, DP, PLL computation, CRTC base/mode/cursor helpers, BIOS scratch handling, framebuffer init, legacy TV adjustments, FMT programming, fbdev, and flip/vblank handlers.

## Control flow
The header has no executable flow, but it defines how runtime display flow is wired: BIOS discovery populates connector/encoder/CRTC structures; connectors use I2C/DP declarations for detection; CRTCs use PLL and scanout helpers for modeset; encoders consume connector and CRTC state; hotplug and flip/vblank handlers update display state asynchronously.

## Dependencies
It includes DRM DP, CRTC, encoder, fixed-point, and modeset-helper headers plus Linux I2C and bit-bang I2C headers. It forward declares several DRM and Radeon structures to reduce include pressure while still exposing large display structs.

## Integration points
Every listed display file relies on this header: `radeon_i2c.c` uses I2C records/channels and router structs; legacy CRTC and encoder files use `radeon_crtc`, `radeon_encoder`, and private encoder structs; IRQ/KMS code uses HPD/CRTC sizing constants; TV code uses TV state and prototypes; framebuffer and DP/Atom paths are declared here for other translation units.

## Risks
This is a broad internal ABI; field layout changes affect many files. Several structs hold hardware register-derived state, so stale or partially initialized fields can break modeset. The header mixes legacy and Atom display declarations, increasing the chance of accidental cross-family misuse. Large dependency reach can hide include-order issues.

## Test/build signals
Compile-time coverage is the primary signal: display objects should build without missing prototypes or struct mismatches. Runtime validation spans connector detection, modeset, DP link training, I2C EDID, TV output, backlight, cursor, pageflip, and fbdev paths.
