# Research: sources/linux/drivers/clk/clk-versaclock7.c

## Purpose
This driver supports Renesas VersaClock 7 devices in the common clock framework over I2C. Unlike the VC3/VC5 drivers, it treats the analog PLL as a mostly opaque fixed-rate source derived from live hardware state, then exposes programmable FODs, IODs, and output gates on top of the existing bank-to-divider routing already programmed in the chip.

## Important APIs and Data Structures
- `struct vc7_driver_data`: owns the I2C client, paged regmap, input clock, fixed-rate APLL clock, programmable divider clocks, and exported outputs.
- `struct vc7_apll_data`: cached APLL configuration read from hardware registers; this block is not directly reprogrammable by the driver.
- `struct vc7_fod_data`, `struct vc7_iod_data`, `struct vc7_out_data`: per-clock state for fractional output dividers, integer output dividers, and output enable control.
- `struct vc7_bank_src_map`: helper that resolves a bank source selector to either an IOD or FOD clock instance.
- Helper arithmetic:
  - `vc7_64_mul_64_to_128()` and `vc7_128_div_64_to_64()` provide wide arithmetic for fractional divider calculations without floating point.
  - `vc7_calc_*()` helpers compute first-stage and second-stage FOD solutions and IOD divisors.
- Regmap configuration is notable:
  - paged 16-bit addressing via `regmap_range_cfg` and page register `VC7_PAGE_ADDR`
  - little-endian multi-write support
  - maple cache with almost all registers treated as volatile

## Control Flow
- `vc7_probe()` is the main entry point.
- Probe sequence:
  1. Allocate and bind `vc7_driver_data`.
  2. Acquire required `xin` clock.
  3. Build the paged I2C regmap.
  4. Read current APLL configuration from hardware with `vc7_get_apll_rate()`.
  5. Register a fixed-rate APLL clock using the measured rate rather than a programmable clock implementation.
  6. Register all FOD clocks, each parented to the APLL.
  7. Register all IOD clocks, also parented to the APLL.
  8. For each exported output, read its bank source selector, resolve that selector to a specific FOD/IOD using `vc7_get_bank_clk()`, then register an output gate clock parented to that divider.
  9. Publish the OF provider with `vc7_of_clk_get()`.
- Runtime register access:
  - `vc7_read_apll()`, `vc7_read_fod()`, `vc7_read_iod()`, and `vc7_read_output()` snapshot hardware state.
  - `vc7_write_fod()` and `vc7_write_iod()` rewrite whole atomic register groups because the hardware applies updates only when the high bits land.
  - `vc7_write_output()` toggles the output disable bit.
- Rate determination:
  - IODs are simple integer divisors bounded to a 25-bit field and a documented minimum divisor.
  - FODs are more complex two-stage dividers with a 34-bit fractional first stage and optional second-stage integer divider. The code explicitly searches for an integer-only second-stage solution before falling back to fractional first-stage results when the first-stage rate would otherwise violate allowed bounds.

## Dependencies
- Linux CCF, I2C, OF, property parsing, and regmap.
- 64-bit math helpers from `math64.h` and custom wide-arithmetic routines in this file.
- OF/I2C match data currently covers `renesas,rc21008a` / `rc21008a`.

## Integration Points
- The driver assumes `xin` exists and uses it as the only root input.
- It does not support reprogramming bank source routing, CLKIN0, CLKIN1, or `XIN_REFIN` as direct bank sources; instead it reads the preexisting bank mapping and mirrors it into the clock tree.
- Consumers access output clocks through the OF provider index, which is mapped to real hardware output numbers by `vc7_map_index_to_output()`.
- Removal path unregisters the provider and the fixed-rate APLL clock, but all divider/output `clk_hw` objects are `devm_`-managed.

## Risks
- The APLL is modeled as fixed-rate after reading current hardware state once during probe. If firmware or another agent changes the APLL later, the Linux model becomes stale.
- `vc7_get_bank_clk()` only supports a subset of bank source selector values. Unsupported existing hardware configurations cause probe failure.
- The driver explicitly states that bank remapping is not supported, so output parentage is descriptive rather than fully controllable.
- `vc7_set_rate()` paths for FOD and IOD rely on cached divider values prepared by `determine_rate`; direct callers that bypass normal CCF rate negotiation would be more fragile.
- Most registers are treated as volatile, which improves freshness but weakens cache value as a debugging aid and increases bus traffic.

## Test/Build Signals
- Build integration is through `module_i2c_driver(vc7_i2c_driver)` and OF/I2C device tables.
- The paged regmap setup, explicit atomic bulk writes, and `can_multi_write = true` are strong source-level signals that this driver’s correctness depends on exact register transaction shape.
- Probe emits targeted failures for missing `xin`, failed APLL reads, unsupported bank source mappings, and clock/provider registration problems.
- There are no dedicated tests in the file; observable runtime validation is limited to successful probe, sensible `clk_get_rate()` results, and error-free bulk read/write operations.
