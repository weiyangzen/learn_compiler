# Research: sources/linux/drivers/gpu/drm/nouveau/dispnv04/dac.c

## Purpose

This file implements analog DAC encoder support for the NV04 display backend. It creates VGA-style encoders, detects analog loads, controls DAC clock routing, handles DPMS, saves/restores output registers, and binds DAC outputs to CRTCs.

## Important APIs/Data Structures

- `nv04_dac_create()` allocates a `struct nouveau_encoder`, initializes a DRM DAC encoder, attaches helper callbacks, and connects it to the connector.
- `nv04_dac_output_offset()` maps DCB output routing bits to RAMDAC register offsets.
- `nv04_dac_detect()` performs legacy head-A load detection by manipulating palette/test registers during hblank sampling.
- `nv17_dac_sample_load()` performs newer load sampling with testpoint data, power control, and optional GPIO setup.
- `nv04_dac_update_dacclk()` and `nv04_dac_in_use()` track DAC clock users on GF4-style display architecture.

## Control Flow

Creation chooses helper callbacks based on `nv_gf4_disp_arch()`: older cards use NV04 detection, newer legacy cards use NV17 load sampling. Detection first avoids outputs already in use, then samples DAC sense lines and returns connected/disconnected. Mode prepare turns the encoder off and disables any flat-panel remnants on the target head. Mode set routes DAC clock to the selected head and configures test-control values. Commit powers the encoder on and logs the connector/head/output. DPMS updates the last mode and toggles DAC clock user state.

## Dependencies

The file depends on DRM encoder helper callbacks, Nouveau connector/encoder/CRTC structures, DCB output metadata, NVIF MMIO/timer helpers, GPIO subdevice helpers, and local display helpers from `hw.h`, `disp.h`, and `dfp.c`.

## Integration Points

`disp.c` calls `nv04_dac_create()` for DCB analog outputs. `crtc.c` mode setting provides the selected CRTC. `dfp.c` exposes `nv04_dfp_disable()` so analog mode set can clear digital state on the same head. `nv04_display()->dac_users` coordinates sharing between multiple analog encoders.

## Risks

Load detection temporarily changes VGA, palette, RAMDAC, power, and GPIO state and must restore it exactly. Several timing loops assume active scanout or hblank transitions. DAC sharing rules are chipset-specific and can produce false disconnected results when another encoder owns the DAC. Register values for newer chips are based on observed behavior.

## Test/Build Signals

Build signals include linkage of `nv04_dac_create()`, `nv17_dac_sample_load()`, and DAC helpers. Runtime validation includes VGA hotplug/load detection, DPMS on/off, dual-head analog routing, suspend/resume restore, and absence of flicker or stale digital routing during analog mode set.
