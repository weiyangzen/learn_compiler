# Research: sources/linux/drivers/clk/sunxi-ng/ccu-sun20i-d1-r.c

## Purpose
This driver registers the D1/R528/T113 PRCM CCU, the reduced always-on clock/reset domain for low-power and system-management peripherals. It exposes the R-domain AHB/APB clocks, a small IR clock tree, a few bus gates, and corresponding reset lines.

## Important APIs/data structures
- Parent tables `r_ahb_apb0_parents` and `r_ir_rx_parents` define firmware-visible clock ancestry.
- `SUNXI_CCU_MP_DATA_WITH_MUX` creates the programmable `r-ahb` and `r-apb0` clocks.
- `SUNXI_CCU_GATE_HWS` and `SUNXI_CCU_MP_DATA_WITH_MUX_GATE` define gated peripheral clocks such as `bus-r-timer`, `bus-r-rtc`, and `r-ir-rx`.
- `sun20i_d1_r_ccu_clks`, `sun20i_d1_r_hw_clks`, `sun20i_d1_r_ccu_resets`, and `sun20i_d1_r_ccu_desc` are the key registration tables.

## Control flow
Probe is simple: map the MMIO resource with `devm_platform_ioremap_resource()`, then hand the register block and descriptor to `devm_sunxi_ccu_probe()`. There is no extra hardware conditioning beyond framework registration. Runtime behavior after probe is table-driven through the generic SUNXI CCU ops.

## Dependencies
The driver depends on the SUNXI CCU framework (`ccu_common.h`, `ccu_reset.h`, `ccu_gate.h`, `ccu_mp.h`), the platform-driver core, and the index definitions from `ccu-sun20i-d1-r.h`.

## Integration points
Integration happens through:
- Device-tree match `allwinner,sun20i-d1-r-ccu`.
- `clk_hw_onecell_data` export for dt-binding clock IDs.
- Reset-controller registration via `ccu_reset_map`.
- The `SUNXI_CCU` namespace imported at module scope.

## Risks
Because the driver does no explicit probe-time sanitization, it assumes firmware or reset defaults are already safe. Any mismatch between the clock/reset index tables and dt-bindings can misroute consumers. Parent naming also matters: unresolved firmware clock names would break registration.

## Test/build signals
Build signals include successful compilation when `CONFIG_SUN20I_D1_R_CCU` is enabled and correct linkage against the shared CCU framework. Runtime signals are successful probe for the D1 R-CCU compatible and correct availability of the exported clocks and resets.
