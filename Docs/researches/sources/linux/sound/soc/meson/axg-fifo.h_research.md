# Research: sources/linux/sound/soc/meson/axg-fifo.h

## Purpose
This header defines the shared AXG FIFO register map, formats, interrupt bits, private state, match data, and exported PCM/probe APIs used by AXG/G12A playback and capture FIFO drivers.

## Important APIs and Data Structures
`AXG_FIFO_CH_MAX`, `AXG_FIFO_FORMATS`, and `AXG_FIFO_BURST` define common stream limits and DMA granularity. Register macros cover `FIFO_CTRL0`, `FIFO_CTRL1`, address registers, interrupt address/status registers, `FIFO_INIT_ADDR`, and `FIFO_CTRL2`.

`struct axg_fifo` stores regmap, pclk, arbiter reset, threshold field, FIFO depth, and IRQ. `struct axg_fifo_match_data` lets variant drivers provide component driver, DAI driver, and threshold register field. Declared functions are the shared PCM callbacks, `axg_fifo_pcm_new()`, and `axg_fifo_probe()`.

## Control Flow
The header has no direct control flow. Variant drivers include it to populate match data and hook the shared exported functions into ASoC component callbacks.

## Dependencies
The header forward-declares Linux clock, platform, regmap, reset, and ASoC types. It assumes bit macros and ALSA PCM format macros are available in including files.

## Integration Points
`axg-fifo.c` implements the declarations. `axg-frddr.c` uses the types and helpers for playback FIFOs; the companion capture FIFO driver outside this work item follows the same pattern. Kconfig/Makefile build shared FIFO support separately from FIFO variants.

## Risks
Register and bit definitions are shared by multiple FIFO variants, so mistakes affect playback and capture. Format changes must remain compatible with downstream serializers and FIFO sample packing. Match data must point to a threshold field matching the hardware generation.

## Test and Build Signals
Build signals include all AXG FIFO users compiling with matching prototypes and exported symbols. Runtime signals include correct register offsets for DMA setup, interrupt acknowledgement, threshold programming, and successful probe for each compatible FIFO variant.
