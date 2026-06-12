# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv50/sor507d.c

## Purpose
`sor507d.c` implements the baseline SOR output-resource callbacks for NV507D/NV837D-style serial output resources.

## Important APIs/data structures
It publishes `const struct nv50_outp_func sor507d`. The callback table contains `sor507d_ctrl()` and `sor507d_get_caps()`.

## Control flow
The control callback folds head polarity and pixel depth into a SOR control word, waits for core push-buffer space, and writes `SOR_SET_CONTROL(or)`. The caps callback marks DP interlace support as true.

## Dependencies
It depends on `core.h`, NVIF push helpers, and `cl507d`/`cl837d` definitions.

## Integration points
`disp.c` calls SOR control through `nv50_sor_update()` and SOR atomic enable/disable. This table is selected by the display core for matching older SOR hardware.

## Risks
SOR control words are accumulated in `nouveau_encoder->ctrl`; stale bits or wrong depth/polarity fields can affect multiple heads using the same OR. The unconditional DP interlace capability may be broader than hardware reality if class selection is wrong.

## Test/build signals
Build validates SOR field macros. Runtime signals include working TMDS/LVDS/DP output control on NV50-era SORs and no malformed control updates during modeset.
