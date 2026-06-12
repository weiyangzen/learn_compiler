# Research: sources/linux/sound/soc/meson/axg-tdm-formatter.c

## Purpose
This file implements the shared AXG TDM formatter framework used by formatter blocks such as TDMIN and TDMOUT. It manages formatter attachment to TDM interface streams, DAPM power events, formatter clocks/resets, channel-mask programming, continuous clocks, and stream start/stop fanout.

## Important APIs and Data Structures
`struct axg_tdm_formatter` stores list linkage, attached stream, driver ops, pclk, formatter clocks, parent selectors, optional reset, enabled state, and regmap. The public APIs are `axg_tdm_formatter_set_channel_masks()`, `axg_tdm_formatter_event()`, `axg_tdm_formatter_probe()`, `axg_tdm_stream_alloc()`, `axg_tdm_stream_free()`, `axg_tdm_stream_start()`, `axg_tdm_stream_stop()`, and `axg_tdm_stream_set_cont_clocks()`.

Driver-specific behavior is supplied by `struct axg_tdm_formatter_driver` and `struct axg_tdm_formatter_ops` from `axg-tdm-formatter.h`.

## Control Flow
Formatter probe reads match data, maps registers, initializes the formatter regmap, obtains pclk, sclk, lrclk, sclk/lrclk parent selectors, optional reset, and registers the supplied component driver.

DAPM PRE_PMU powers up a formatter: enable pclk, parent formatter sclk/lrclk selectors to the active TDM interface clocks, get the stream from the formatter-specific widget traversal, attach to the stream, and enable immediately if the stream is already running. PRE_PMD detaches, disables the formatter, disables pclk, and clears the stream pointer.

Stream start marks the stream ready and enables all attached formatters. Formatter enable resets hardware, sets sclk phase to match interface format expectations, calls the formatter-specific prepare op, enables signal clocks, and calls the formatter-specific enable op. Stream stop disables all attached formatters. Continuous clock helper enables/disables interface MCLK/SCLK/LRCLK based on DAI format.

## Dependencies
The file depends on clocks, resets, regmap MMIO, ASoC DAPM/component APIs, platform/OF matching, `axg-tdm.h`, and `axg-tdm-formatter.h`.

## Integration Points
`axg-tdmin.c` supplies one formatter driver using this framework. TDM interface DAIs allocate `struct axg_tdm_stream` objects and trigger `axg_tdm_stream_start/stop()`. Formatter DAPM widgets attach to those streams so formatters can be powered independently but synchronized with interface triggers.

## Risks
Correct operation depends on DAPM graph traversal returning a valid backend stream. The channel-mask distribution algorithm mirrors hardware lane/slot placement and will warn/fail if stream channels exceed available mask slots. Reset before each enable works around random lane restart shifts on some SoCs; removing it risks channel swaps. Clock parent and phase changes must occur before formatter enable.

## Test and Build Signals
Build signals include `SND_MESON_AXG_TDM_FORMATTER` compiling and exporting symbols used by formatter drivers. Runtime signals include DAPM PRE_PMU/PRE_PMD attaching and detaching formatters, stream start enabling all powered formatters, correct TDM lane channel placement, stable channel order after repeated starts, and continuous-clock format flags enabling interface clocks as expected.
