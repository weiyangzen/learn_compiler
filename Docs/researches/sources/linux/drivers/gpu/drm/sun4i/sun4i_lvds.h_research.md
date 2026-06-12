# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_lvds.h

## Purpose
This header exposes the LVDS initialization entry point used by the sun4i TCON driver.

## Important APIs/Data Structures
- `sun4i_lvds_init(struct drm_device *drm, struct sun4i_tcon *tcon)` initializes an LVDS encoder/connector or bridge attachment for a TCON.

## Control Flow
The header defines no runtime flow. It establishes the call boundary from TCON bind logic into `sun4i_lvds.c`.

## Dependencies
The declaration relies on DRM device and `struct sun4i_tcon` types being available to the including source.

## Integration Points
`sun4i_tcon.c` includes this header and invokes `sun4i_lvds_init()` when device-tree routing indicates an LVDS panel and the SoC quirk set supports LVDS.

## Risks
The API returns `0` both when LVDS is successfully initialized and when no panel/bridge is found, so callers must rely on DT routing checks to distinguish intentional absence from active output setup.

## Test/Build Signals
Build signal is successful compilation of TCON/LVDS integration. Runtime coverage is provided by TCON channel 0 bind paths that select LVDS instead of RGB.
