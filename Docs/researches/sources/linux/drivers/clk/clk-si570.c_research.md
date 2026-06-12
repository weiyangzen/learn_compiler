# Research: sources/linux/drivers/clk/clk-si570.c

## Purpose
This driver exposes Silicon Labs Si570/Si571/Si598/Si599 programmable oscillators as a single Linux clock. It reads factory divider state to infer the crystal frequency, supports both small and large output-frequency changes, and handles device variants with different maximum frequencies and optional temperature-stability register offsets.

## Important APIs and data structures
- `struct clk_si570_info` carries per-variant capabilities: `max_freq` and whether temperature-stability handling is required.
- `struct clk_si570` stores regmap, divider offset, inferred `fxtal`, cached divider state (`n1`, `hs_div`, `rfreq`), current output frequency, and client pointer.
- `si570_get_divs()` reads `hs_div`, `n1`, and `rfreq` from hardware.
- `si570_get_defaults()` optionally recalls NVM, reads factory settings, and infers the internal crystal frequency from the known factory output.
- `si570_calc_divs()` searches legal `hs_div` and `n1` combinations that keep the DCO inside the allowed range.
- `si570_set_frequency()` and `si570_set_frequency_small()` implement the large-change and small-change programming sequences.

## Control flow
- `si570_probe()` allocates state, applies variant data, optionally adjusts register offsets for 7 ppm devices via the `temperature-stability` DT property, reads `factory-fout`, creates a regmap, derives default divider/crystal state with `si570_get_defaults()`, registers the `clk_hw`, and exports it as an OF clock provider.
- If `clock-frequency` is present in DT, probe immediately calls `clk_set_rate()` to program an initial output.
- `si570_recalc_rate()` rereads live divider state, recomputes the frequency from the inferred crystal, and falls back to cached `data->frequency` on read failure.
- `si570_determine_rate()` returns zero for a zero request, uses the small-change path when the requested delta is below 3500 ppm, and otherwise recomputes legal divider settings with `si570_calc_divs()`.
- `si570_set_rate()` validates the request against variant-specific bounds, picks the small-change or large-change path based on the same 3500 ppm threshold, then updates the cached current frequency.
- The large-change path freezes the DCO, rewrites HS/N1 plus RFREQ, unfreezes, asserts `NEWFREQ`, and waits up to 10 ms. The small-change path freezes multiplier updates only, adjusts RFREQ proportionally, unfreezes, and waits roughly 100 us.

## Dependencies
- Linux common clock framework.
- I2C plus regmap with restricted writable/volatile registers.
- Device tree properties `factory-fout`, optional `temperature-stability`, optional `clock-frequency`, and optional `silabs,skip-recall`.
- 64-bit divider math for stable RFREQ scaling and crystal-frequency inference.

## Integration points
- OF compatibles map to two capability groups: `silabs,si570`/`si571` and `silabs,si598`/`si599`.
- The clock name can come from `clock-output-names`.
- The driver exports exactly one OF clock via `of_clk_hw_simple_get`.

## Risks
- Probe depends on a correct `factory-fout` DT property; without it, the inferred crystal frequency and every subsequent rate computation are wrong.
- The 3500 ppm split between small and large programming sequences is critical because the small path reuses current divisors and only scales RFREQ.
- `si570_recalc_rate()` logs an error and returns cached frequency on hardware read failure, so downstream consumers may see stale but plausible data instead of a hard error.
- Variant-specific offset handling for 7 ppm devices depends on DT accurately reporting `temperature-stability`.

## Test/build signals
- Driver entry is `module_i2c_driver(si570_driver)` with both I2C and OF tables.
- Probe-time correctness is signaled by successful default-state inference and optional initial `clk_set_rate()`.
- There are no selftests in the file; timing sleeps, regmap access success, and the probe info log showing the current frequency are the main runtime signals.
