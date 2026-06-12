# Research: sources/linux/drivers/clk/clk-si5341.c

## Purpose
This driver exposes Silicon Labs Si5340/41/42/44/45 programmable clock generators to the Linux common clock framework over I2C. It models the chip as one root PLL clock, a bank of synthesizers, and a bank of output clocks, and it can either adopt an already-programmed device state or fully reprogram the device from built-in defaults plus device-tree parameters.

## Important APIs and data structures
- `struct clk_si5341` is the top-level device state: regmap, input clocks, chip capabilities, VCO rate cache, regulator handles, and per-synth/per-output objects.
- `struct clk_si5341_synth` and `struct clk_si5341_output` wrap `struct clk_hw` for synthesizer and output clock registration.
- `struct clk_si5341_output_config` carries per-output DT configuration such as electrical format, VDD selection, synth-master behavior, and always-on state.
- `si5341_decode_44_32()` and `si5341_encode_44_32()` translate the device’s 44-bit numerator plus 32-bit denominator register format used by PLL and synth fractional dividers.
- Clock ops are split across `si5341_clk_ops` for the root PLL parent mux, `si5341_synth_clk_ops` for synth enable/rate control, and `si5341_output_clk_ops` for output enable/rate/parent control.
- `of_clk_si5341_get()` exposes three provider groups: outputs, synthesizers, and the root PLL.

## Control flow
- Probe starts in `si5341_probe()`, which first waits for `DEVICE_READY` using raw SMBus reads in `si5341_wait_device_ready()` to avoid regmap page side effects during NVM load.
- Probe resolves four possible input clocks (`in0`, `in1`, `in2`, `xtal`), optional per-output `vddoN` regulators, and per-output DT electrical settings via `si5341_dt_parse_dt()`.
- `si5341_probe_chip_id()` reads the part number and selects output/synth counts plus register offset tables for the exact Si534x variant.
- The driver decides whether a full initialization is needed through the `silabs,reprogram` DT flag or `si5341_is_programmed_already()`. If reprogramming is needed, it snapshots current settings into the regcache, sends a device preamble, switches regmap to cache-only mode, and stages a large built-in default register set.
- `si5341_clk_select_active_input()` validates or reroutes the active input source, programs the input mux/buffer state, and prepares the chosen upstream Linux clock.
- If initialization is needed, `si5341_initialize_pll()` writes the PLL fractional multiplier from DT (`silabs,pll-m-num` / `silabs,pll-m-den`) or falls back to an inferred 14 GHz target.
- The driver then registers the root PLL `clk_hw`, each synthesizer clock, and each output clock. Outputs can optionally propagate rate changes upward when `silabs,synth-master` is set.
- After provider registration, cached writes are synchronized to hardware, `si5341_finalize_defaults()` performs reset/postamble steps, and probe polls until input loss and PLL lock alarms clear.
- Runtime rate changes on synths flow through `si5341_synth_clk_set_rate()`, which computes integer or reduced fractional ratios against cached `freq_vco` and commits them with an update strobe. Output rate changes flow through `si5341_output_clk_set_rate()`, which only adjusts the output R divider and optional force-by-2 bit.

## Dependencies
- Linux common clock framework (`clk_hw`, composite parent/rate propagation, `devm_clk_hw_register`).
- I2C plus regmap with paged address translation and Maple caching.
- Optional per-output regulators from the regulator framework.
- Device tree for compatibles, optional reprogram flags, PLL ratios, electrical output parameters, and provider naming.
- Sysfs is used to publish lock/input-present status and clear sticky alarms.

## Integration points
- Upstream input clocks are consumed by name: `in0`, `in1`, `in2`, and `xtal`.
- Downstream consumers can request clocks through the OF provider with two arguments: group and index. Group `0` is outputs, `1` is synthesizers, `2` is the root PLL.
- Regulator names `vddo0` through `vddo9` influence output voltage configuration bits.
- The driver supports compatibles `silabs,si5340`, `silabs,si5341`, `silabs,si5342`, `silabs,si5344`, and `silabs,si5345`.

## Risks
- The reprogramming path is stateful and timing-sensitive: wrong preamble/postamble sequencing, premature PAGE access, or failed cache sync can leave the device in a partially programmed state.
- `si5341_initialize_pll()` falls back to an inferred 14 GHz PLL target when DT ratios are absent; that preserves functionality but may degrade jitter because synths may need fractional division.
- Output electrical settings depend on regulator voltages and DT properties; mismatches can produce invalid VDD selection or unsupported signaling levels.
- The driver enables and disables multiple regulators and an upstream input clock during probe; failure paths must unwind correctly to avoid partial power configuration.
- The root PLL `recalc_rate` returns kHz-scaled values because the true VCO exceeds 32-bit range, so consumers should rely on the cached `freq_vco` inside the driver for precise synth math.

## Test/build signals
- Driver entry is `module_i2c_driver(si5341_driver)`, so build success requires the file to compile cleanly as an I2C clock driver.
- `MODULE_DEVICE_TABLE()` entries exist for both I2C IDs and DT compatibles, which is a strong signal that probe is expected through standard Linux device matching.
- Probe includes explicit readiness and lock polling (`si5341_wait_device_ready()`, `regmap_read_poll_timeout()` on status), so boot-time validation relies on hardware status convergence rather than unit tests.
- There are no selftests or debugfs hooks in this file; the main operational signals are successful provider registration, sysfs status files, and absence of lock/loss errors during probe.
