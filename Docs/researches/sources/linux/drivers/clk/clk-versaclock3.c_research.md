# Research: sources/linux/drivers/clk/clk-versaclock3.c

## Purpose
This driver exposes Renesas VersaClock 3 devices as a Linux common clock framework provider over I2C. It models the chip as a fixed topology of reference input, PFD muxes, PFDs, PLLs, divider muxes, read-only output dividers, output muxes, and six exported clocks (`ref`, `se1`, `se2`, `se3`, `diff1`, `diff2`). It also supports pushing a raw `renesas,settings` register image from device tree before clock registration.

## Important APIs and Data Structures
- `struct vc3_hw_data`: shared wrapper for `struct clk_hw`, a `regmap`, per-clock metadata pointer, and cached divider state used during `determine_rate`/`set_rate`.
- `struct vc3_pfd_data`, `struct vc3_pll_data`, `struct vc3_div_data`, `struct vc3_clk_data`: describe register offsets, bit masks, divider tables, and PLL VCO limits for the specific logical block.
- Static topology arrays: `clk_pfd_mux[]`, `clk_pfd[]`, `clk_pll[]`, `clk_div_mux[]`, `clk_div[]`, `clk_mux[]`, and exported `clk_out[]`. The file hardcodes the full clock tree rather than discovering it dynamically.
- `regmap` API: `regmap_read`, `regmap_write`, `regmap_update_bits`, and `devm_regmap_init_i2c` are the only hardware access path.
- CCF hooks:
  - `vc3_pfd_*` implement pre-divider handling and bypass/div2 selection.
  - `vc3_pll_*` compute and program integer or integer+fractional feedback dividers.
  - `vc3_div_*` wrap divider-table based output dividers.
  - `vc3_*_mux_*` expose parent selection.
  - `devm_clk_hw_register_*` and `devm_of_clk_add_hw_provider` publish the tree.

## Control Flow
- `vc3_probe()` is the entry point from the `i2c_driver`.
- Probe sequence:
  1. Create an I2C regmap with an 8-bit register space capped at `0x24`.
  2. Optionally read `renesas,settings`; if present, write all 37 configuration registers in order.
  3. Register PFD mux clocks.
  4. Register PFD clocks.
  5. Fetch variant-specific data from the OF match entry.
  6. Register PLL clocks, patching PLL2 VCO limits from variant data.
  7. Register divider mux clocks.
  8. Register divider clocks.
  9. Register output mux clocks, patching the `SE2` selection bit mask from variant data.
  10. Register six exported outputs, with `ref` as a fixed-factor root and the others as fixed-factor wrappers around output muxes.
  11. Install an OF clock provider using `vc3_of_clk_get()`.
- Rate changes propagate top-down through `CLK_SET_RATE_PARENT`:
  - PFD selection enforces a <=50 MHz PLL input and either bypasses, divides by 2, or programs an M divider.
  - PLL rate calculation clamps into variant VCO ranges and stores programmed integer/fractional values in `vc3_hw_data`.
  - Divider clocks mostly operate as read-only views backed by register-encoded divider tables.
  - Output mux `determine_rate` retries with a multiplied requested rate when a parent cannot directly satisfy the target.

## Dependencies
- Linux common clock framework headers and helpers from `clk-provider.h`.
- I2C and regmap subsystems for transport and cached register access.
- OF matching via `dev_ids[]` for `renesas,5p35023` and `renesas,5l35023`.
- Divider helper APIs such as `divider_determine_rate`, `divider_get_val`, and `divider_recalc_rate`.

## Integration Points
- Device tree:
  - Optional `renesas,settings` raw register block.
  - Compatible strings select either the `vc3_5p` or `vc3_5l` hardware configuration.
- Clock consumers access outputs through the OF provider index handled by `vc3_of_clk_get()`.
- The implementation relies on CCF parent propagation instead of custom sequencing logic, so consumers that request an output rate may indirectly reprogram upstream PFDs and PLLs.

## Risks
- The clock topology is stored in global static arrays. A second device instance would reuse and mutate shared `regmap`, VCO, and bit-mask state, so multi-device safety is weak.
- Several `regmap_read` and `regmap_update_bits` calls inside rate and mux helpers ignore return codes. Hardware or bus errors can silently degrade rate reporting.
- Divider blocks are marked `CLK_DIVIDER_READ_ONLY`; if firmware/device tree expectations assume writable output dividers, Linux will not program them.
- The raw `renesas,settings` path blindly overwrites the full configuration window. A malformed DT payload can invalidate the chip state before clocks are registered.
- `vc3_clk_mux_determine_rate()` retries by scaling the requested rate upward, which is pragmatic but non-obvious and could produce surprising parent-rate decisions.

## Test/Build Signals
- Build integration is via `module_i2c_driver(vc3_driver)` and `MODULE_DEVICE_TABLE(of, dev_ids)`.
- There are no selftests, debugfs hooks, or explicit runtime validation paths in this file.
- Source-level validation signals are mostly probe-time error returns from `devm_clk_hw_register()` and `devm_of_clk_add_hw_provider()`.
- The driver emits direct errors for invalid output indices and malformed `renesas,settings` array sizes, but most rate logic relies on CCF behavior rather than dedicated assertions.
