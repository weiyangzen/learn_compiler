# Research: sources/linux/sound/soc/fsl/fsl_rpmsg.h

## Purpose

`fsl_rpmsg.h` defines the private data structures shared by the Freescale/NXP RPMsg audio CPU DAI driver. It separates SoC capability tables from per-device clock, card, low-power-audio, and DMA-buffer state.

## Important APIs/Data Structures

- `struct fsl_rpmsg_soc_data` contains supported ALSA rate bits and PCM format bits for a SoC compatible.
- `struct fsl_rpmsg` stores optional `ipg`, `mclk`, `dma`, `pll8k`, and `pll11k` clocks, an optional sound-card platform device, SoC data, active `mclk` stream bitmask, low-power-audio flags, and per-direction buffer sizes.

## Control Flow

This header has no executable logic. `fsl_rpmsg.c` populates `struct fsl_rpmsg` during probe, reads `soc_data` to mutate the DAI template, updates `mclk_streams` in `hw_params`/`hw_free`, and uses `buffer_size` and LPA flags for the broader RPMsg audio path.

## Dependencies

The declarations rely on `struct clk` and `struct platform_device` being visible from the C file's Linux headers. ALSA rate/format bit values are stored but not defined here.

## Integration Points

The SoC data struct is attached to OF match entries in `fsl_rpmsg.c`. The private struct is stored with `platform_set_drvdata()` and retrieved by DAI ops and runtime PM callbacks. The clock members integrate with common clock framework parent selection and runtime enable/disable.

## Risks

`mclk_streams` is a bitmask for playback/capture ownership and must stay synchronized with clock enables. Buffer sizes are indexed by ALSA stream direction, so any new direction-like use must preserve `[2]` assumptions. `force_lpa` is documented in the private struct but not actively used in the inspected C file, so consumers should confirm the intended low-power policy.

## Test/Build Signals

Compile signals include successful inclusion from `fsl_rpmsg.c` after clock/platform headers. Runtime signals are indirect: SoC data correctly constrains DAI capabilities, private clock pointers are optional-safe, LPA buffer sizing matches `fsl,enable-lpa`, and `mclk_streams` returns to zero after stream teardown.
