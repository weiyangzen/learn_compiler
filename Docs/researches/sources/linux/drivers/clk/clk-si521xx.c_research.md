# Research: sources/linux/drivers/clk/clk-si521xx.c

## Purpose
This driver supports Skyworks Si52144/Si52146/Si52147 PCIe clock generators by exposing each populated differential output as a clock, allowing output gating, and optionally tuning output amplitude from device tree. The actual output frequency is modeled as a fixed multiplication of the parent clock rather than something programmed inside this driver.

## Important APIs/Data Structures
`struct si521xx` stores the I2C client, custom regmap, per-output `struct si_clk` objects, encoded chip topology, and amplitude setting. `struct si_clk` carries the clock hardware plus the exact OE register/bit used to gate that output. Custom I2C regmap callbacks are required because reads and writes use a protocol with an explicit byte-count field; helper functions such as `si521xx_diff_idx_to_reg_bit()` convert model topology metadata into real OE bits.

## Control Flow
`si521xx_probe()` gets the encoded chip-info bitmap from match data, parses optional `skyworks,out-amplitude-microvolt`, creates the custom regmap, programs one-byte readback mode, registers one clock per populated differential output, and finally adds the OF provider. Each output clock reports its rate as `parent * 4`, delegates parent-rate rounding to the upstream clock, and uses `prepare/unprepare` to set or clear the OE bit for that channel. Suspend/resume rely on regcache to restore programmed state.

## Dependencies
The driver depends on I2C, regmap with custom bus operations, OF match data that encodes the output topology, and the common clock framework. It also expects a meaningful parent clock from index 0 of the OF clock spec.

## Integration Points
Boards bind it via `skyworks,si52144`, `skyworks,si52146`, or `skyworks,si52147`. Consumers use the OF provider to request each differential output by index, while board DT can tune the common output amplitude property.

## Risks
Clock rate control is effectively a no-op here; consumers must understand that the parent clock determines the real output frequency. The output-to-register mapping is derived from compact bitmaps, so an incorrect model encoding silently gates the wrong pins. There is also an apparent table inconsistency for `si52147`: the I2C ID table uses `SI521XX_OE_MAP(0x17, 0xf8)` while the OF match table uses `SI521XX_OE_MAP(0x15, 0xf8)`, which is a plausible source of wrong channel mapping on DT-probed systems.

## Test/Build Signals
Build integration is via `module_i2c_driver()` with OF and I2C modalias support plus simple PM ops. Runtime validation includes successful provider registration, correct parent-rate propagation, and expected gating of each differential output. No explicit tests are present in the file.
