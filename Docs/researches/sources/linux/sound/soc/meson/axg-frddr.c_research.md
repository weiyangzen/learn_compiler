# Research: sources/linux/sound/soc/meson/axg-frddr.c

## Purpose
This file implements the AXG/G12A/SM1 FRDDR playback FIFO front-end DAI variants. It supplies playback-specific DAI ops, DAPM output routing controls, SoC-specific output selection layouts, and match data for the shared AXG FIFO probe/PCM implementation.

## Important APIs and Data Structures
Important DAI functions include `axg_frddr_dai_hw_params()`, `axg_frddr_dai_startup()`, `axg_frddr_dai_shutdown()`, `g12a_frddr_dai_prepare()`, and `axg_frddr_pcm_new()`. DAI ops are split into AXG and G12A variants because G12A needs a prepare-time read pointer reset through `CTRL1_FRDDR_FORCE_FINISH`.

Key data objects are `axg_frddr_dai_drv`, `g12a_frddr_dai_drv`, `axg_frddr_component_drv`, `g12a_frddr_component_drv`, `sm1_frddr_component_drv`, and corresponding `axg_fifo_match_data` structures.

## Control Flow
The platform driver matches `amlogic,axg-frddr`, `amlogic,g12a-frddr`, or `amlogic,sm1-frddr` and delegates probe to `axg_fifo_probe()`. Startup enables pclk and applies single-buffer mode. DAI hw_params trims FIFO depth to the smaller of period size and hardware depth and writes the resulting depth field. G12A prepare toggles force-finish to reset the read pointer to `FIFO_INIT_ADDR`. PCM component callbacks are the shared AXG FIFO open/close/hw_params/hw_free/pointer/trigger helpers.

DAPM differs by generation: AXG has one demux to one of eight outputs; G12A/SM1 expose three source paths, enable switches, and demuxes, with SM1 using `FIFO_CTRL2` for selection bits.

## Dependencies
The file depends on ASoC DAI/DAPM APIs, regmap, clocks, platform/OF module APIs, and `axg-fifo.h`.

## Integration Points
FRDDR nodes are recognized by `axg-card.c` as playback front ends. The DAPM outputs feed downstream TDM/SPDIF/codec paths. The shared FIFO component in `axg-fifo.c` owns DMA and IRQ behavior, while this file owns playback routing and SoC-specific front-end setup.

## Risks
SoC variants use different output-selection registers and DAPM topologies; choosing wrong match data misroutes audio. FIFO depth calculation assumes period bytes are at least one burst. G12A/SM1 need `FIFO_INIT_ADDR` and force-finish sequencing from the shared G12A hw_params path and prepare op.

## Test and Build Signals
Build signals include `SND_MESON_AXG_FRDDR` selecting shared FIFO support and resolving exported FIFO helpers. Runtime signals include probe for all compatible strings, playback FE creation by the AXG card, DAPM output selection controls routing to expected sinks, correct DMA pointer reset on G12A/SM1, and stable period IRQs through shared FIFO operations.
