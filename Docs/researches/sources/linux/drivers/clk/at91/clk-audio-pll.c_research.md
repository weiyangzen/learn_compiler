# Research: sources/linux/drivers/clk/at91/clk-audio-pll.c

## Purpose
This file implements the SAMA5D2 audio PLL family as three related clocks: a fractional PLL source, a PMC output divider, and a PAD output divider. It handles register programming, rate approximation, and clock registration for the audio-specific analog PLL hardware.

## Important APIs/Data Structures
- `struct clk_audio_frac`, `struct clk_audio_pad`, and `struct clk_audio_pmc` store the cached hardware programming state for the three clock flavors.
- `AUDIO_PLL_FOUT_MIN`, `AUDIO_PLL_FOUT_MAX`, `AUDIO_PLL_ND_MAX`, and related macros define the legal hardware parameter space.
- `clk_audio_pll_fout()` and `clk_audio_pll_frac_compute_frac()` are the core rate-calculation helpers for the fractional source.
- Three `clk_ops` tables (`audio_pll_frac_ops`, `audio_pll_pad_ops`, `audio_pll_pmc_ops`) expose different control surfaces for the three hardware outputs.
- `at91_clk_register_audio_pll_frac()`, `_pad()`, and `_pmc()` are the public constructors consumed by SoC setup code and legacy DT compatibility hooks.

## Control Flow
- Enable paths program the relevant PMC audio PLL registers: FRAC toggles reset, writes `fracr`, and enables the PLL; PAD and PMC write their divider fields and enable their corresponding outputs.
- Recalc paths use cached software state rather than rereading registers, so the driver treats `set_rate()` as the authoritative state transition before `enable()`.
- Determine-rate for FRAC clamps requests into the legal 620-700 MHz range, computes the best `nd`/`fracr`, and reports the realized rate. PAD and PMC each search divisor combinations that best approximate the requested output.
- `set_rate()` stores computed dividers or fractional parameters into the in-memory object; actual register programming occurs on `enable()`.
- Registration functions allocate the clock object, fill a `clk_init_data` block, select the proper `clk_ops`, and register the `clk_hw`.

## Dependencies
- Linux common clock core plus `clk_round_rate()`/`clk_hw_round_rate()` for parent-assisted rate approximation.
- PMC register definitions from `<linux/clk/at91_pmc.h>`.
- Regmap access through syscon-backed PMC mappings.
- `pmc.h` only for prototypes and consistent subsystem integration; the core logic is local to this file.

## Integration Points
- SAMA5D2 and compatible SoC setup code use these constructors to add `audiopll_fracck`, `audiopll_pmcck`, and `audiopll_padck` into the broader PMC tree.
- Generated clocks can nominate the audio PLL PMC output as a changeable parent, so this file indirectly influences `clk-generated.c` decisions for audio peripherals.
- The legacy DT compatibility layer in `dt-compat.c` also exposes these clocks as standalone OF providers.
- PAD and PMC outputs request parent-rate changes through `CLK_SET_RATE_PARENT`, so the FRAC clock becomes the shared policy point for audio-rate negotiation.

## Risks
- The FRAC, PMC, and PAD objects cache programming values in software; external firmware or concurrent register writers can desynchronize hardware from the driver's model.
- The PAD divider search intentionally skips redundant divisor combinations, which is subtle and easy to regress if the hardware encoding rules change.
- Because multiple consumers may share the same FRAC parent, the first active user can effectively lock the source rate for the others.
- There is no explicit lock in this file; it relies on the common clock framework’s gating rules and serialized clock operations to avoid conflicting updates.

## Test/Build Signals
- Build signal: the file must compile with AT91 audio PLL register macros and clock-core APIs enabled.
- Runtime signal: enabling each of the three exported clocks should update distinct register fields and produce rates consistent with the cached divisor/fraction state.
- Integration signal: audio generated clocks and I2S/class-D users should successfully round rates through these clocks when `CLK_SET_RATE_PARENT` is in play.
- Failure signal: unsupported requested rates or illegal divisor/fraction combinations return `-EINVAL`, which blocks clock enable or parent-rate negotiations higher in the tree.
