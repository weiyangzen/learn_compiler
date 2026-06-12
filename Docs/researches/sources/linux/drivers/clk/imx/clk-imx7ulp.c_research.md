# Research: sources/linux/drivers/clk/imx/clk-imx7ulp.c

## Purpose
Defines the i.MX7ULP clock topology across several hardware sub-blocks rather than one monolithic CCM node. Each `CLK_OF_DECLARE` initializer registers the clocks owned by one functional island such as SCG1, PCC2, PCC3, or SMC1.

## Important APIs/Data Structures
- Selector arrays like `pll_pre_sels`, `scs_sels`, `periph_bus_sels`, and `arm_sels`: map register bitfields to parent clock names for system, PLL, and peripheral muxes.
- `ulp_div_table`: common divider encoding shared by SCG-derived bus and PLL divider/gate clocks.
- `struct clk_hw_onecell_data` allocations in each init function: separate onecell providers for SCG1, PCC2, PCC3, and SMC1 ranges.
- Registration helpers `imx_clk_hw_pllv4`, `imx_clk_hw_pfdv2`, `imx7ulp_clk_hw_composite`, `imx_clk_hw_cpu`, and gate/divider helpers: these define the actual clock graph pieces.

## Control Flow
- `imx7ulp_clk_scg1_init()` allocates the SCG1 clock table, imports externally supplied base clocks (`rosc`, `sosc`, `sirc`, `firc`, `upll`), maps registers, and registers PLL pre-selects, PLLs, PFDs, muxes, and system/core/NIC/DDR clocking.
- The SCG1 path explicitly builds CPU clocks with `imx_clk_hw_cpu`, pairing divider, system-select, SPLL-select, and FIRC fallback clocks.
- `imx7ulp_clk_pcc2_init()` and `imx7ulp_clk_pcc3_init()` each map their PCC register block and register a mixture of simple gates and composite peripheral clocks for timers, SPI, I2C, UART, USB, display, GPU, and MMDC-related blocks.
- `imx7ulp_clk_smc1_init()` is narrow: it only registers the ARM mode-select mux that chooses between normal and high-speed core domains.
- Each initializer validates its table, publishes an OF provider for its local clock ID range, and PCC blocks additionally call `imx_register_uart_clocks()`.

## Dependencies
- Uses DT clock IDs from `dt-bindings/clock/imx7ulp-clock.h`.
- Requires per-block device-tree nodes compatible with `"fsl,imx7ulp-scg1"`, `"fsl,imx7ulp-pcc2"`, `"fsl,imx7ulp-pcc3"`, and `"fsl,imx7ulp-smc1"`.
- Depends on the common clock framework plus i.MX-specific helpers from `"clk.h"`.

## Integration Points
- Publishes four distinct clock providers via `CLK_OF_DECLARE`, matching the hardware partitioning of SCG, PCC, and SMC blocks.
- Consumes externally named root clocks from the same DT node for oscillator and UPLL inputs.
- Exposes composite peripheral clocks that downstream device drivers use directly for baud-rate, bus-rate, or functional-clock programming.
- UART integration is explicit through `imx_register_uart_clocks()` in PCC2 and PCC3.

## Risks
- The split-provider design means consumers depend on correct DT wiring between multiple clock domains; missing one provider can break only part of the SoC and be harder to diagnose.
- Several clocks are marked critical or rate-parenting, especially DDR and NIC clocks, so an incorrect mux/divider configuration can destabilize memory or the bus fabric.
- `WARN_ON(!base)` leaves initialization partially dependent on successful MMIO mapping without richer recovery.
- The comment that xPLL configuration cannot change while enabled makes ordering and parent selection around PLL setup especially sensitive.

## Test/Build Signals
- Successful build requires the block-local clock ID ranges (`IMX7ULP_CLK_*_END`) to match the number of registered entries per provider.
- Local validation is via `imx_check_clk_hws()` and successful `of_clk_add_hw_provider()` calls in each init function.
- Runtime signals include working CPU clock switching between normal/HSRUN modes, stable DDR/NIC critical clocks, and usable PCC-generated clocks for UART, USB, display, and GPU clients.
