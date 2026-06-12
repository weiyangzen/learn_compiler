# Research: sources/linux/drivers/gpu/drm/sun4i/sun8i_ui_layer.h

## Purpose
This header provides the UI layer register map and the plane initializer declaration for Allwinner sun8i mixer UI channels.

## Important APIs/Data Structures
Register macros compute per-layer offsets for attributes, size, coordinates, pitch, top/bottom buffer addresses, fill color, high address registers, and overlay size. Attribute bit macros cover enable, alpha mode, framebuffer format, and alpha value. The public function is `sun8i_ui_layer_init_one()`.

## Control Flow
The header has no executable control flow. It parameterizes the `.c` implementation by converting a channel base and overlay index into concrete MMIO register offsets.

## Dependencies
It includes `drm_plane.h` and forward declares `struct sun8i_mixer` and `struct sun8i_layer`. The macros assume standard kernel bit macros are available through included contexts.

## Integration Points
`sun8i_ui_layer.c` uses these macros in atomic update paths. Mixer initialization code uses the exported initializer to create DRM planes for UI-capable channels.

## Risks
The per-layer stride of `0x20` and overlay-size offsets are hardware ABI. A wrong macro silently directs writes into unrelated mixer registers. Alpha mode constants must match hardware interpretation for pixel versus combined alpha.

## Test/Build Signals
Compilation of the UI layer and mixer code validates macro names and initializer signature. Runtime validation requires layer enable, pitch/address, alpha, zpos, and scaler tests on UI channels.
