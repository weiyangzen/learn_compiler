# Research: sources/linux/drivers/clk/mmp/clk-audio.c

## Purpose
- Implements the MMP2 audio clock controller as a platform driver. It exposes the audio PLL plus gated/divided SSPA-facing clocks through the common clock framework.

## Important APIs/Data Structures
- `struct mmp2_audio_clk` owns MMIO state, clock hardware objects, saved suspend state, and onecell clock provider storage.
- `audio_pll_recalc_rate()`, `audio_pll_determine_rate()`, and `audio_pll_set_rate()` map hardware register encodings to supported output frequencies using the static `predivs[]` and `postdivs[]` tables.
- `register_clocks()` registers one PLL, two muxes, three dividers, and three gates with `devm_clk_hw_register()`.

## Control Flow
- `mmp2_audio_clk_probe()` allocates state, maps registers, enables runtime PM/PM clocks, then calls `register_clocks()`.
- PLL rate selection is table-driven: the driver searches predivider and postdivider combinations that match the parent rate and desired output.
- Suspend saves the three audio control registers and calls `pm_clk_suspend()`. Resume restores clocks with `pm_clk_resume()` followed by register writes.

## Dependencies
- Uses the common clock framework, platform bus, runtime PM, and `pm_clk_*()` helpers.
- Consumes DT binding IDs from `dt-bindings/clock/marvell,mmp2-audio.h`.

## Integration Points
- Publishes clocks with `of_clk_add_hw_provider()` for audio consumers.
- Depends on firmware clock names `vctcxo`, `i2s0`, `i2s1`, and `audio`.

## Risks
- Supported PLL outputs are limited to the hardcoded rate tables; unsupported requests fail with `-ERANGE`.
- The suspend path is wired through `SET_RUNTIME_PM_OPS`, so correctness depends on the platform using runtime PM semantics consistently.

## Test/Build Signals
- Build signal: standalone module-style platform driver with `module_platform_driver()`.
- Runtime signal: registration failures bubble out of probe, and PLL mismatch paths return `0` rate or `-ERANGE`, which are useful probe/runtime diagnostics.
