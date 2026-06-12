# Research: sources/linux/drivers/gpu/drm/aspeed/aspeed_gfx.h

## Purpose
`aspeed_gfx.h` defines the ASPEED GFX driver's private device state, shared init declarations, and hardware register/bitfield names.

## Important APIs/Data Structures
- `struct aspeed_gfx` embeds `struct drm_device`, MMIO base, clock/reset handles, SCU regmap, SoC-specific register offsets, FIFO threshold settings, a simple display pipe, and one connector.
- `to_aspeed_gfx()` converts from DRM device to private state.
- `aspeed_gfx_create_pipe()` and `aspeed_gfx_create_output()` are the internal component initializers.
- Register macros cover CRT control, timing, framebuffer address, offset, thresholds, cursor/OSD registers, and color-format/sync/vblank bits.

## Control Flow
No runtime flow lives in the header; it defines the state and constants consumed by probe, pipe, and connector code.

## Dependencies
It depends on DRM device and simple-KMS helper types plus Linux MMIO/clock/reset/regmap users in implementation files.

## Integration Points
All ASPEED GFX C files include this header, making it the contract between platform setup, CRTC programming, and output creation.

## Risks
SoC register offsets differ between AST2400/2500/2600 and are stored in runtime fields, so constants and config data must stay aligned with hardware.

## Test/Build Signals
Build all ASPEED GFX objects and test mode enable, vblank, framebuffer base updates, and syscon DAC control across supported compatibles.
