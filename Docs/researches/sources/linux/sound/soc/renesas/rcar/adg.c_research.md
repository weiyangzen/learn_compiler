# Research: sources/linux/sound/soc/renesas/rcar/adg.c

## Purpose
`adg.c` manages the R-Car Audio Clock Generator. It discovers input clocks, derives BRGA/BRGB clocks for 44.1 kHz and 48 kHz families, exposes optional clock outputs, and programs ADG timing selectors for SSI, SRC, and CMD modules.

## Important APIs/Data Structures
- `struct rsnd_adg` stores the ADG module, input/output clocks, cached input rates, BRG register values, and derived BRG rates.
- `rsnd_adg_probe()` allocates ADG state, initializes its `rsnd_mod`, gets clocks, registers clock outputs, and enables ADG clocks.
- `rsnd_adg_clk_query()`, `rsnd_adg_ssi_clk_try_start()`, and `rsnd_adg_ssi_clk_stop()` are used by SSI clock setup.
- `rsnd_adg_set_src_timesel_gen2()` and `rsnd_adg_set_cmd_timsel_gen2()` program SRC/CMD timing source selectors.
- Debug support is `rsnd_adg_clk_dbg_info()` under `DEBUG` or `CONFIG_DEBUG_FS`.

## Control Flow
Probe initializes the ADG pseudo module, resolves `"adg"` and audio input clocks, computes BRRA/BRRB/BRGCKR state from `clock-frequency`, registers fixed-rate `audio_clkout*` providers when requested, enables ADG/input clocks, and emits debug clock information. Runtime SSI clock start queries an exact parent or BRG match, writes `AUDIO_CLK_SEL*`, and toggles `BRGCKR_31` to select the 44.1 kHz or 48 kHz BRG family. SRC/CMD timing setup computes input/output selector values, writes `SRCIN_TIMSEL*`, `SRCOUT_TIMSEL*`, `CMDOUT_TIMSEL`, and enables dividers when generated clocks are used. Remove unregisters clock providers, disables ADG/input clocks, and unregisters the internally created null clock.

## Dependencies
This file depends on Linux clk/provider APIs, device-tree properties such as `clock-frequency` and `#clock-cells`, and the shared `rsnd_mod_*` register abstraction from `rsnd.h`/`gen.c`. It also queries SSI pin sharing, SRC rates, and stream runtime state through `rsnd_ssi_is_pin_sharing()`, `rsnd_src_get_in_rate()`, and `rsnd_src_get_out_rate()`.

## Integration Points
SSI calls ADG to select and stop serial clock sources. SRC and CMD call ADG to align sampling-rate-converter and command timing with runtime or converted rates. Core suspend/resume uses `rsnd_adg_clk_disable()` and `rsnd_adg_clk_enable()`. Debugfs includes ADG clock state before per-module register dumps.

## Risks
Clock selection is constrained to exact input/BRG matches for SSI clocks, while SRC/CMD timing selection uses closest divider search, so unsupported clock trees can fail late. The null clock fallback makes missing optional clocks non-fatal but may hide board description issues. Gen-specific naming and the SSI8/SSI9 special cases are fragile. `rsnd_adg_ssi_clk_try_start()` writes `adg->ckr` before updating the cached value, so changes around BRG selection need careful review.

## Test/Build Signals
Useful build signals are successful compilation with clk provider support and no missing register enum mappings. Runtime signals include probe logs, `debugfs` ADG clock output, successful `clk_get_rate()` capture during enable, and playback/capture at 44.1 kHz and 48 kHz family rates. Device-tree tests should cover absent optional clocks, onecell and simple clkout providers, Gen4 one-input-clock mode, and invalid `clock-frequency` lengths.
