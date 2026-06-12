# Research: sources/linux/drivers/clk/ti/fapll.c

## Purpose
This file implements the TI DM816x Flying Adder PLL (FAPLL) driver. It registers the main PLL and up to seven synthesizer outputs, supports bypass vs locked mode, programs multiplier/divider values, handles synthesizer fractional/post-divider logic, and exports all outputs through a onecell OF provider.

## Important APIs/data structures
- `struct fapll_data`: parent PLL object with MMIO base, parent clocks, bypass polarity, and `clk_onecell_data` output registry.
- `struct fapll_synth`: child synthesizer object with optional frequency/divider registers and back-pointer to the parent PLL.
- Parent PLL ops: `ti_fapll_enable()`, `ti_fapll_disable()`, `ti_fapll_is_enabled()`, `ti_fapll_recalc_rate()`, `ti_fapll_get_parent()`, `ti_fapll_determine_rate()`, `ti_fapll_set_rate()`.
- Synth ops: `ti_fapll_synth_enable()`, `ti_fapll_synth_disable()`, `ti_fapll_synth_is_enabled()`, `ti_fapll_synth_recalc_rate()`, `ti_fapll_synth_determine_rate()`, `ti_fapll_synth_set_rate()`.
- Registration helpers: `ti_fapll_synth_setup()` and `ti_fapll_setup()` with `CLK_OF_DECLARE("ti,dm816-fapll-clock", ...)`.

## Control flow
`ti_fapll_setup()` is the entry point. It allocates the parent PLL object, resolves the reference and bypass parents, maps MMIO, detects whether the bypass bit is inverted, registers the main PLL clock, then scans `clock-output-names` and optional `clock-indices` to create child synthesizers.

Each synthesizer can have:
- hardwired 32.768 KHz output (audio special case),
- divider-only mode if no frequency register is present,
- or fractional frequency plus post-divider mode.

Parent PLL set-rate toggles bypass, updates the main multiplier/divider fields, waits for relock if enabled, and restores normal mode. Synth set-rate either uses a post-divider alone or reprograms the fractional divider first, then commits the post-divider.

## Dependencies
- Common clock framework direct registration APIs.
- OF MMIO mapping and clock-parent resolution.
- `clock.h` only for shared include conventions; this file mostly stands alone.
- DM816x DT nodes that advertise `"ti,dm816-fapll-clock"`.

## Integration points
- `clk-816x.c` force-enables some clocks that can be outputs of this driver.
- Synthesizer outputs are published as a onecell provider and also registered as `clkdev` aliases by output name.

## Risks
- `ti_fapll_wait_lock()` loops on `readl_relaxed(fd->base)` and breaks when the register reads zero, which assumes zero means an unusable state rather than a valid unlocked value.
- Main-divider support below parent rate is intentionally not implemented.
- The driver infers hardware quirks from MMIO offsets (`is_audio_pll_clk1`, `fapll_is_ddr_pll`), which is brittle if register layout changes.

## Test/build signals
- Build signal: onecell provider registration and `CLK_OF_DECLARE` mark this as early OF-driven clock code.
- Runtime signal: successful lock avoids `%s failed to lock` errors.
- Runtime signal: child outputs should appear under the declared `clock-output-names` and be retrievable via OF or `clkdev`.
