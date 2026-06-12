# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_rgb.h

## Purpose
This header exposes the RGB output initialization API used by the TCON driver for channel 0 parallel-display outputs.

## Important APIs/Data Structures
- `sun4i_rgb_init(struct drm_device *drm, struct sun4i_tcon *tcon)` initializes the RGB encoder and its panel connector or bridge attachment.

## Control Flow
The header has no executable control flow. It defines the boundary from TCON bind logic into `sun4i_rgb.c`.

## Dependencies
It relies on DRM device and `struct sun4i_tcon` declarations being visible to users.

## Integration Points
`sun4i_tcon.c` includes this header and calls `sun4i_rgb_init()` when a TCON channel 0 output is not routed to LVDS.

## Risks
The API treats missing panel/bridge as a non-fatal disabled output. Callers must avoid assuming that a zero return means a connector was created.

## Test/Build Signals
Build signal is successful TCON/RGB linkage. Runtime coverage comes from channel 0 panel or bridge setups that result in a DRM connector or bridge chain.
