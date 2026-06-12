# Research: sources/linux/drivers/clk/clk-versaclock5.c

## Purpose
This file implements an I2C common-clock driver for IDT/Renesas VersaClock 5 and related VersaClock 6 parts. It turns the device into a programmable hierarchy of input mux, optional crystal doubler, PFD, PLL/VCO, FOD output dividers, and output clocks, while also applying selected board-specific electrical configuration from device tree.

## Important APIs and Data Structures
- `struct vc5_chip_info`: per-model capability descriptor with FOD/output counts, feature flags, and VCO max frequency.
- `struct vc5_driver_data`: central runtime object holding the I2C client, regmap, parent input clocks, and all logical clock instances.
- `struct vc5_hw_data`: per-PLL/FOD clock state with cached integer and fractional divider fields.
- `struct vc5_out_data`: output-clock wrapper including deferred electrical configuration masks for `CLK_OUTPUT_CFG0`.
- CCF operations:
  - `vc5_mux_ops` choose between `xin` and `clkin`.
  - `vc5_dbl_ops` represent the optional PFD frequency doubler.
  - `vc5_pfd_ops`, `vc5_pll_ops`, and `vc5_fod_ops` implement the main programmable rate path.
  - `vc5_clk_out_ops` handle output enable, parent selection, and board-level mode/power/slew programming.
- Regmap helpers are used heavily, including `regmap_bulk_read`, `regmap_bulk_write`, `regmap_set_bits`, `regmap_clear_bits`, and cache support for suspend/resume.

## Control Flow
- `vc5_probe()` builds the clock tree dynamically based on the matched chip model.
- Probe sequence:
  1. Allocate `vc5_driver_data` and bind it to the I2C client.
  2. Fetch optional parent clocks `xin` and `clkin`; accept internal XTAL emulation for models with `VC5_HAS_INTERNAL_XTAL`.
  3. Create the regmap, then apply top-level DT properties `idt,shutdown` and `idt,output-enable-active`.
  4. Optionally program external crystal load capacitance from `idt,xtal-load-femtofarads`.
  5. Register input mux clock.
  6. If supported, register the frequency doubler clock.
  7. Register PFD clock, then PLL clock.
  8. Register each FOD clock according to `clk_fod_cnt`.
  9. Register the special mux-connected `OUT0_I2C_SELB` clock.
  10. Register remaining output clocks, fetch per-output DT child configuration (`OUTn` nodes), and store desired electrical settings for activation time.
  11. Publish the OF clock provider through `vc5_of_clk_get()`.
- Rate programming path:
  - `vc5_pfd_*` either bypass the predivider, use the dedicated divide-by-2 path, or program an integer reference divider.
  - `vc5_pll_*` compute a 12-bit integer and 24-bit fractional feedback divider and push five consecutive registers.
  - `vc5_fod_*` compute a 12-bit integer plus 30-bit fractional divider, bulk-write a 14-byte configuration window, then toggle a documented-as-magic global reset bit because hardware update semantics require it.
- Output preparation is stateful:
  - `vc5_clk_out_prepare()` optionally sets a reserved bypass-sync bit on supported chips to avoid cross-output glitches, enables the FOD path if currently disabled, enables the output buffer, and then applies cached mode/voltage/slew bits.
  - `vc5_clk_out_unprepare()` only disables the buffer.

## Dependencies
- Linux subsystems: common clock framework, I2C, regmap, OF/property parsing, PM, and DT bindings from `dt-bindings/clock/versaclock.h`.
- OF and I2C identification tables cover multiple VC5/VC6 models.
- Suspend/resume depends on regcache support rather than custom state reconstruction.

## Integration Points
- Input clocks:
  - `xin` and `clkin` are requested by name from the parent device tree graph.
  - Certain variants synthesize an internal fixed-rate 25 MHz XTAL parent when no external `xin` exists.
- Device tree configuration:
  - Top-level properties control shutdown polarity and crystal loading.
  - Child nodes named `OUT1`..`OUTn` contribute electrical mode, output voltage, and slew percentage.
- Consumers acquire exported outputs through the OF clock provider index.
- Because all clocks use `CLK_SET_RATE_PARENT`, a consumer rate request on one output can drive upstream mux/PFD/PLL/FOD reprogramming.

## Risks
- The driver writes a reserved register bit (`VC5_RESERVED_X0_BYPASS_SYNC`) and toggles an undocumented global-reset workflow because hardware behavior requires it. That is practical but fragile across undocumented silicon revisions.
- Output tree registration mixes logical output numbering with model-specific remapping (`vc5_map_index_to_output()`), so reasoning about `clk_out[]` versus hardware output numbers is easy to get wrong.
- `vc5_fod_determine_rate()` intentionally clamps away the `0xfff + fractional` divider case because it suppresses output; that protects against one hardware pitfall but hides the exact silicon rule behind a simplified limit.
- Probe has several manual cleanup branches because some clocks are `devm_`-managed and the internal XTAL clock is not. Error-path skew is possible if future edits add more non-devm allocations.
- No explicit locking surrounds most regmap transactions; correctness depends on serialized clock framework operations and chip tolerance for these sequences.

## Test/Build Signals
- Build hooks are `module_i2c_driver(vc5_driver)`, OF/I2C device tables, and `SIMPLE_DEV_PM_OPS`.
- Regmap caching plus `vc5_suspend()`/`vc5_resume()` provide a clear power-management validation signal: resume must be able to resync the register map.
- The source contains many `dev_err_probe()` failures for malformed DT properties, missing parents, provider registration failures, and invalid output configuration.
- There are no dedicated unit tests or selftests in the file; runtime confidence comes from probe success, rate recalculation behavior, and successful regmap programming.
