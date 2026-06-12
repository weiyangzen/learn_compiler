# Research: sources/linux/sound/soc/meson/axg-tdmout.c

## Purpose
Implements the Amlogic AXG/G12A/SM1 TDM output formatter platform driver. It routes one of several TDM input streams through a DAPM mux/PGA into a hardware TDMOUT block and programs slot, width, skew, gain, masks, reset, and enable state.

## Important APIs/data structures
Key structures are `axg_tdm_formatter_driver`, `axg_tdm_formatter_ops`, SoC-specific component drivers, and the `axg_tdm_stream` obtained from the connected backend DAI. Register definitions cover `TDMOUT_CTRL0/1`, mask, gain, mute, and swap registers. Public integration is via `module_platform_driver()` and `axg_tdm_formatter_probe`.

## Control flow
DAPM events call shared formatter logic, which calls `axg_tdmout_get_tdm_stream()`, `axg_tdmout_prepare()`, `axg_tdmout_enable()`, and `axg_tdmout_disable()`. Prepare validates DAI format, applies SoC skew quirks, writes slot/sample/physical-width fields, fixes LRCLK inversion, programs swap, and delegates channel masks.

## Dependencies
Depends on ASoC core, regmap, OF platform matching, and local `axg-tdm-formatter.h`. It relies on `axg_tdm_lrclk_invert()`, `axg_tdm_formatter_event()`, and `axg_tdm_formatter_set_channel_masks()`.

## Integration points
OF compatibles select AXG, G12A, or SM1 variants. DAPM routes expose `IN n`, `SRC SEL`, `ENC`, and `OUT`; mixer controls expose lane gain and gain enable with a different bit on SM1.

## Risks
Unsupported physical widths or DAI formats fail at runtime. Recursive DAPM traversal assumes a reachable backend DAI. Skew and gain bit differences are SoC-specific and easy to regress.

## Test/build signals
Build depends on the Meson ASoC formatter objects and successful resolution of local AXG TDM helpers. Runtime smoke signals are DAPM route creation, mux switching, and playback with 8/16/32-bit physical formats.
