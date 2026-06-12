# Research: sources/linux/drivers/clk/ingenic/jz4760-cgu.c

## Purpose
This file models the richer dual-PLL JZ4760/JZ4760B clock tree. It describes two PLLs, multiple main bus clocks, many muxable divider outputs for USB, GPU, PCM, GPS, and storage, plus gate clocks and fixed RTC derivation for a more complex CGU than earlier JZ47xx parts.

## Important APIs and data structures
- `jz4760_cgu_clocks[]` is the complete descriptor table.
- `jz4760_cgu_calc_m_n_od()` is a SoC-specific PLL parameter calculator used by both PLL0 and PLL1.
- `jz4760_cgu_cpccr_div_table`, `jz4760_cgu_pll_half_div_table`, and `pll_od_encoding[]` capture hardware encoding quirks.
- `jz4760_cgu_init()` binds the table to the generic CGU engine and shared PM helper.

## Control flow
- `CLK_OF_DECLARE_DRIVER` binds both `ingenic,jz4760-cgu` and `ingenic,jz4760b-cgu` to the same init function.
- `jz4760_cgu_init()` maps registers and registers all clocks through `ingenic_cgu_new()` and `ingenic_cgu_register_clocks()`.
- PLL rate requests use the custom `jz4760_cgu_calc_m_n_od()` hook to satisfy the SoC’s divider constraints before generic programming logic writes the registers.
- All remaining runtime behavior is inherited from `cgu.c`.

## Dependencies
- Shared Ingenic CGU infrastructure and PM helper.
- JZ4760 binding IDs.
- Polling and clock framework support exercised through the generic engine.

## Integration points
- Exports one provider for both JZ4760 and JZ4760B DT compatibles, intentionally ignoring the small B-variant differences.
- Uses mixed parent sets where some divider paths can bypass division for `EXT` via `bypass_mask`.
- Marks CPU and memory clocks critical to protect system liveness.

## Risks
- The comment explicitly states that JZ4760B differences are unimplemented, so the shared compatible handling may be good enough for Linux but not exhaustive.
- PLL1 still has a TODO noting it can depend on PLL0; the current model simplifies that relationship.
- Several divider/gate paths use hardware busy/change bits; if those encodings are wrong, rate programming can fail silently or hang waiting for nonexistent state changes.

## Test/build signals
- Build signal is successful compilation for both JZ4760 and JZ4760B compatible usage.
- Runtime signal is correct provider registration and working mux/divider branches for USB, GPU, MMC, and multimedia clocks.
- Rate-change validation should focus on the custom PLL calculator and busy-bit divider paths such as DDR, LCD, and derived peripheral outputs.
