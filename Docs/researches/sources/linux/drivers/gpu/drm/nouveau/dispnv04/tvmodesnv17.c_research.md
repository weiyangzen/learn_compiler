# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/tvmodesnv17.c

## Purpose
This file contains NV17 internal TV encoder norm tables, fixed display modes, filter/rescaler coefficient generation, hardware TV state save/load, and property update helpers for low-definition and component TV modes.

## Important APIs/Data Structures
- `nv17_tv_norm_names[]` and `nv17_tv_norms[]` define PAL/NTSC and HD/component norm metadata, including raw TV encoder bytes or CTV register tables.
- `struct filter_params fparams[2][4]` and `tv_setup_filter()` generate horizontal and vertical filter coefficients from overscan, flicker, and scaling ratios.
- `nv17_tv_state_save()` and `nv17_tv_state_load()` transfer TV encoder, PTV, and filter state.
- `nv17_tv_modes[]` provides low-definition framebuffer modes.
- `nv17_tv_update_properties()`, `nv17_tv_update_rescaler()`, and `nv17_ctv_update_rescaler()` apply live TV properties.

## Control Flow
Mode setup copies a norm's base register table into `struct nv17_tv_state`. Property helpers then specialize subconnector routing, saturation, hue, overscan, and filter coefficients. Low-definition modes update PTV filters and TV encoder registers; component modes update RAMDAC flat-panel scaling registers. Save/load paths snapshot indexed TV encoder registers, PTV filters, and selected PTV control registers, then pulse register `0x3e` after restore to latch changes.

## Dependencies
The file depends on `tvnv17.h` for state structures and PTV access helpers, `nvreg.h` constants through included headers, DRM mode structures, and nouveau CRTC/RAMDAC helpers visible through the included nouveau headers.

## Integration Points
`tvnv17.c` consumes the mode/norm tables and calls the update/save/load helpers during encoder creation, mode set, commit, property changes, and restore. The generated filter state is written into the same PTV block used by NV17 TV DPMS and detection.

## Risks
Large parts of the filter model are explicitly described as empirical guesswork, so changes risk visual regressions on real TV outputs. Raw register tables have little semantic validation. Component/interlaced paths avoid rescaling in some cases because hardware behavior is limited.

## Test/Build Signals
Compile coverage validates the table initializers and fixed-point arithmetic. Runtime signals include stable PAL/NTSC/HD mode lists, visible response to overscan/flicker/saturation/hue properties, correct save/restore of TV state, and no corrupted output when switching between low-definition and component norms.
