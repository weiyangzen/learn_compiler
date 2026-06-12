# Research: sources/linux/drivers/clk/mmp/clk-pxa1908-apmu.c

## Purpose
- Implements the PXA1908 APMU clock driver for higher-speed peripheral clocks, especially PLL1 gate exports and SDH composite clocks.

## Important APIs/Data Structures
- `pll1_gate_clks[]` publishes gateable versions of several PLL1-derived root clocks from `APMU_CLK_GATE_CTRL`.
- `sdh_mix_config` defines the shared SDH mux/divider hardware layout used for SDH0/1/2.
- `apmu_gate_clks[]` models USB plus three SDH leaf gates.

## Control Flow
- `pxa1908_axi_periph_clk_init()` registers general gate clocks first, then creates three mix clocks by retargeting `sdh_mix_config.reg_clk_ctrl` to each SDH register, and finally registers the SDH/USB gates.
- `pxa1908_apmu_probe()` maps registers, creates an auxiliary `"power"` device, initializes the onecell provider, and registers the APMU clocks.

## Dependencies
- Uses the auxiliary bus, common clock framework, and shared MMP mix/gate helpers.
- Consumes `dt-bindings/clock/marvell,pxa1908.h`.

## Integration Points
- Bound to `marvell,pxa1908-apmu` as a platform driver.
- The auxiliary `"power"` child suggests tight coordination with a separate power-controller function for the same hardware block.

## Risks
- The mix clocks are registered by name but not inserted into `unit->clk_table`, so consumer access is name-based.
- Probe can fail on auxiliary-device creation even if the clock portion itself is otherwise valid.

## Test/Build Signals
- Build signal: module-style platform driver with OF match table.
- Runtime signal: `dev_err_probe()` is used for auxiliary device creation failures, improving error reporting during bring-up.
