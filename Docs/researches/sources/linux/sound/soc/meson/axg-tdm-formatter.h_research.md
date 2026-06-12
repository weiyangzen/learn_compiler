# Research: sources/linux/sound/soc/meson/axg-tdm-formatter.h

## Purpose
This header defines the formatter-driver interface for AXG TDM formatter blocks. It declares formatter hardware quirks, formatter operation callbacks, formatter driver descriptors, and shared formatter/stream helper APIs.

## Important APIs and Data Structures
`struct axg_tdm_formatter_hw` carries hardware quirks such as `skew_offset`. `struct axg_tdm_formatter_ops` provides callbacks to get the active stream from a DAPM widget, enable/disable hardware, and prepare registers for a stream. `struct axg_tdm_formatter_driver` bundles component driver, regmap config, ops, and quirks.

Declared APIs are `axg_tdm_formatter_set_channel_masks()`, `axg_tdm_formatter_event()`, and `axg_tdm_formatter_probe()`.

## Control Flow
The header has no runtime control flow. Formatter implementations define an `axg_tdm_formatter_driver`, attach it as OF match data, and use `axg_tdm_formatter_probe()` plus `axg_tdm_formatter_event()` to participate in the shared formatter lifecycle.

## Dependencies
The header includes `axg-tdm.h` for `struct axg_tdm_stream` and TDM constants. It forward-declares platform, regmap, DAPM widget, and kcontrol types.

## Integration Points
`axg-tdm-formatter.c` implements the declared helpers. `axg-tdmin.c` consumes the interface for the TDM input formatter; TDM output formatter code in the same directory follows the same contract.

## Risks
Formatter ops must be complete and consistent: missing `get_stream`, `prepare`, `enable`, or `disable` callbacks would break DAPM power events. Quirk values such as skew offset directly affect bit alignment. Component/regmap descriptors in match data must match the formatter hardware generation.

## Test and Build Signals
Build signals include formatter implementations compiling against the callback signatures. Runtime signals include formatter probe using match data, DAPM events calling the shared event handler, and formatter-specific prepare/enable/disable callbacks being reached with valid stream state.
