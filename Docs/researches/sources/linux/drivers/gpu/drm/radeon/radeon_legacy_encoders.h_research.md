# Research: sources/linux/drivers/gpu/drm/radeon/radeon_legacy_encoders.h

## Purpose
This private header declares the small public surface of the legacy encoder implementation. It lets connector/modeset setup code initialize legacy encoders and register LVDS backlight support without exposing the implementation details.

## Important APIs/data structures
- `radeon_legacy_backlight_init(struct radeon_encoder *, struct drm_connector *)` initializes native legacy LVDS backlight support for an encoder/connector pair.
- `radeon_add_legacy_encoder(struct drm_device *, uint32_t encoder_enum, uint32_t supported_device)` creates or updates a legacy encoder for a BIOS/object-table entry.

## Control flow
The header has no executable control flow. Include guards prevent duplicate declarations.

## Dependencies
The declarations rely on `struct radeon_encoder`, `struct drm_connector`, and `struct drm_device` being visible to includers through other Radeon/DRM headers.

## Integration points
`radeon_legacy_encoders.c` implements both functions. Legacy connector discovery uses `radeon_add_legacy_encoder()` to populate DRM encoder lists, while LVDS connector setup can call `radeon_legacy_backlight_init()` after encoder private data is available.

## Risks
Prototype changes must remain synchronized with the implementation and all includers. Because this header intentionally avoids data structure definitions, include ordering must provide the required forward declarations or definitions.

## Test/build signals
Compile-time linkage of legacy connector and encoder setup is the key signal. Runtime validation belongs to the implementation report for `radeon_legacy_encoders.c`.
