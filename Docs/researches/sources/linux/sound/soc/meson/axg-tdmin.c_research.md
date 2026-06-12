# Research: sources/linux/sound/soc/meson/axg-tdmin.c

## Purpose
This file implements the AXG/G12A/SM1 TDM input formatter. It supplies formatter-specific DAPM widgets/routes, source mux, stream discovery, register preparation, reset/enable sequencing, and match data for the shared AXG TDM formatter framework.

## Important APIs and Data Structures
The file defines TDMIN register offsets and fields, `axg_tdmin_regmap_cfg`, DAPM widgets for `IN 0..15`, `SRC SEL`, `DEC`, and `OUT`, and routes from selected input through the decoder to output. The formatter callbacks are `axg_tdmin_get_tdm_stream()`, `axg_tdmin_prepare()`, `axg_tdmin_enable()`, and `axg_tdmin_disable()`, collected in `axg_tdmin_ops`.

`axg_tdmin_drv` is the `struct axg_tdm_formatter_driver` match data with skew offset 3.

## Control Flow
The platform driver matches `amlogic,axg-tdmin`, `amlogic,g12a-tdmin`, or `amlogic,sm1-tdmin` and delegates probe to `axg_tdm_formatter_probe()`. The DAPM `DEC` widget uses `axg_tdm_formatter_event()` for PRE_PMU/PRE_PMD.

When powered, the shared formatter code asks `axg_tdmin_get_tdm_stream()` to walk DAPM source paths until it finds the backend DAI and returns its capture stream. Prepare computes input bit skew from DAI format and quirk offset, selects I2S-style or DSP-style mode, compensates LRCLK inversion, programs slot width, clears LSB-first behavior, writes a static swap value, and calls the shared channel-mask writer. Enable applies out/in reset sequencing and sets enable; disable clears enable.

## Dependencies
The file depends on ASoC DAPM/component APIs, regmap, platform/OF module APIs, `axg-tdm-formatter.h`, and the shared TDM stream/interface definitions.

## Integration Points
TDM interface capture streams are allocated in `axg-tdm-interface.c`; this formatter attaches to those streams through the DAPM graph. AXG machine-card links route physical TDM inputs through TDMIN and onward to capture front ends.

## Risks
DAPM graph traversal must find a connected backend DAI; otherwise formatter power-up fails. Skew settings differ by format and quirk offset, so bit alignment is sensitive to both DT-compatible match data and DAI format. Only supported formats are I2S, left-justified, right-justified, DSP_A, and DSP_B through the switch logic; unexpected formats fail. Static swap configuration may not cover exotic lane layouts.

## Test and Build Signals
Build signals include `SND_MESON_AXG_TDMIN` selecting formatter/interface support and compiling with shared formatter symbols. Runtime signals include source mux selection among `IN 0..15`, successful DAPM power events on `DEC`, correct capture stream attachment, valid channel masks written to TDMIN mask registers, and stable captured channel order across repeated starts.
