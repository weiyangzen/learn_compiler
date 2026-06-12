# Research: sources/linux/drivers/gpu/drm/radeon/radeon_atombios.h

## Purpose

This header exposes a small private AtomBIOS display interface for the radeon driver. It forward-declares the DRM and radeon structures needed by callers and publishes helper prototypes for TV timings, Atom encoder creation, and Atom-driven backlight setup.

## Important APIs/Data Structures

- Forward declarations: `struct drm_connector`, `struct drm_device`, `struct drm_display_mode`, `struct radeon_device`, and `struct radeon_encoder`.
- `radeon_atom_get_tv_timings()` retrieves an AtomBIOS analog-TV timing entry into a DRM display mode.
- `radeon_add_atom_encoder()` registers an AtomBIOS-described encoder for a supported device mask and capability set.
- `radeon_atom_backlight_init()` initializes panel backlight support for a radeon Atom encoder and its DRM connector.
- The include guard is `__RADEON_ATOMBIOS_H__`.

## Control Flow

- This file has no runtime control flow; it is a declaration boundary.
- Compilation units that parse AtomBIOS or build display topology include it to call the three exported helpers without needing full struct definitions in this header.
- Implementations live in other radeon display files, while callers pass already-owned device, encoder, connector, and mode objects.

## Dependencies

- Depends on Linux integer type availability for `uint32_t` and `u16` through the surrounding radeon include environment.
- The declared APIs depend conceptually on DRM connector/mode objects and radeon's AtomBIOS/private encoder structures.
- No external headers are included directly beyond relying on prior include context; the header uses forward declarations to keep coupling low.

## Integration Points

- `radeon_atombios.c` calls `radeon_add_atom_encoder()` during connector and encoder discovery.
- TV encoder setup can call `radeon_atom_get_tv_timings()` to translate BIOS timing records into DRM modes.
- LVDS/eDP panel setup can call `radeon_atom_backlight_init()` when wiring backlight control to a connector and encoder.

## Risks

- Because the header relies on external type definitions for `uint32_t` and `u16`, include ordering matters unless included after normal radeon/kernel type headers.
- Prototype drift between this header and the implementation would break cross-file display initialization.
- The sparse interface hides ownership expectations; callers must know from implementation context whether returned mode data, encoders, or backlight state require further cleanup.

## Test/Build Signals

- Build signal: any mismatch in function signatures should surface at compile time in display initialization files.
- Integration signal: successful AtomBIOS display probing should create expected encoders and support TV/backlight flows that call these declarations.
- Regression signal: missing include dependencies can appear as unknown type-name errors when this header is included from a new translation unit.
