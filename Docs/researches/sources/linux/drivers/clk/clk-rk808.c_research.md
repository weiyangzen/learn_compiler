# Research: sources/linux/drivers/clk/clk-rk808.c

## Purpose
This driver exposes the low-frequency clock outputs on Rockchip RK80x/RK81x PMICs. It models two 32.768 kHz outputs, with `clkout1` as always-fixed and `clkout2` as a software-gated output whose control register varies by PMIC variant.

## Important APIs/Data Structures
`struct rk808_clkout` holds the shared regmap and two `clk_hw` instances. `rk808_clkout_recalc_rate()` hardcodes the 32.768 kHz rate, while variant-specific `prepare`, `unprepare`, and `is_prepared` implementations for `clkout2` operate through `regmap_update_bits()` and `regmap_read()`. `rkpmic_get_ops()` selects the correct `clk_ops` table based on the parent MFD variant.

## Control Flow
`rk808_clkout_probe()` inherits the parent OF node, allocates state, gets the PMIC regmap from the parent MFD, registers `clkout1`, registers `clkout2` with either RK808-style or RK817-style gating semantics, and adds a two-clock OF provider using `of_clk_rk808_get()`. Runtime activity is minimal: only `clkout2` gate transitions touch hardware.

## Dependencies
The file depends on the RK808 MFD core, regmap, platform child devices created by that MFD, and optional `clock-output-names` properties. It has no direct MMIO or power-management layer of its own.

## Integration Points
Clock consumers request phandle indices 0 or 1 from the PMIC child node. The driver integrates tightly with the parent PMIC instance through `dev_get_drvdata()` and `dev_get_regmap()` and uses the PMIC variant ID to select control-register semantics.

## Risks
Only `clkout2` gating is modeled; if future variants change `clkout1` behavior or base frequency, the abstraction becomes incomplete. Variant handling is intentionally narrow and defaults most PMICs onto the RK808 path, so adding new IDs must be reviewed carefully. The RK817 `is_prepared` path returns `0` on read failure instead of propagating the error, which can hide regmap issues.

## Test/Build Signals
The file builds as a standard platform module and relies on the parent MFD to instantiate it. Runtime validation is successful registration of both outputs and correct enable/disable behavior on `clkout2`. No dedicated tests are embedded in the file.
