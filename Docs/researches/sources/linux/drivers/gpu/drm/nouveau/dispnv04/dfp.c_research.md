# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/dfp.c

## Purpose

This file implements digital flat-panel output support for the NV04 display backend, covering LVDS and TMDS encoders. It programs flat-panel timing registers, scaling, dithering, TMDS/LVDS BIOS scripts, DPMS, backlight workarounds, and optional external TMDS transmitter initialization.

## Important APIs/Data Structures

- `nv04_dfp_create()` creates LVDS or TMDS DRM encoders from DCB outputs.
- `nv04_dfp_get_bound_head()` and `nv04_dfp_bind_head()` inspect and program head binding for on-chip TMDS/LVDS paths.
- `nv04_dfp_disable()` turns off flat-panel timing generation on a head.
- `nv04_dfp_update_fp_control()` manages shared flat-panel users and writes `NV_PRAMDAC_FP_TG_CONTROL`.
- `nv04_dfp_mode_set()` builds flat-panel horizontal/vertical timing, scaling, dithering, and FP control state.
- `nv04_tmds_slave_init()` probes and initializes off-chip SIL164-like TMDS encoders.

## Control Flow

Mode fixup chooses the connector native mode for GPU scaling unless scaling is disabled or the requested mode exceeds native dimensions. Prepare powers the encoder down, sets SEL_CLK routing, and programs CRTC LCD routing bits. Mode set fills FP timing arrays, chooses native/center/scale mode, computes aspect scaling with fixed-point math, determines dual-link requirements, and programs dithering state. Commit runs TMDS or LVDS BIOS scripts, refreshes FP control from hardware, configures DAC test control, optionally programs an external TMDS slave, then turns DPMS on. LVDS DPMS may run panel power scripts and platform backlight workarounds before updating FP control and SEL_CLK.

## Dependencies

The file depends on DRM encoder helpers and fourcc, Nouveau connector/encoder/CRTC structures, DCB output metadata, BIOS LVDS/TMDS helpers, NVIF MMIO access, NVKM I2C probing, SIL164 platform data, and local helpers from `hw.h`, `disp.h`, and `dac.c`.

## Integration Points

`disp.c` calls `nv04_dfp_create()` for LVDS and TMDS DCB outputs. `dac.c` calls `nv04_dfp_disable()` when analog mode setting needs a clean head. `hw.c` saves/loads the FP registers prepared here. External I2C encoder glue is used for off-chip TMDS transmitters.

## Risks

Flat-panel routing is highly hardware- and BIOS-dependent. Incorrect SEL_CLK, LCD routing, dual-link, or script ordering can blank panels or bind the wrong head. Scaling math modifies valid display regions and must preserve aspect ratios. LVDS power scripts and backlight controls are sensitive during DPMS and resume. Off-chip transmitter detection handles ambiguous BIOS entries at shared I2C addresses.

## Test/Build Signals

Build signals include successful linkage with BIOS, I2C, and SIL164 interfaces. Runtime validation includes LVDS native/scaled/centered modes, TMDS single- and dual-link modes, DPMS panel off/on, dithering property behavior, external transmitter initialization, and suspend/resume restore.
