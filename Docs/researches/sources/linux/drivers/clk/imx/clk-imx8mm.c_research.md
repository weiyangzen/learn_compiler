# Research: sources/linux/drivers/clk/imx/clk-imx8mm.c

## Purpose
Registers the i.MX8MM clock controller hierarchy, spanning Anatop PLLs, derived fixed-factor outputs, composite core/bus/peripheral roots, CCGR gates, and the exported CPU clock. The file is the main CCM provider for the SoC.

## Important APIs/Data Structures
- Global `clk_hw_data`/`hws` arrays indexed by `IMX8MM_CLK_*`: the master registry for every exposed clock.
- Large parent-name tables such as `imx8mm_*_sels`: declarative source lists for core, bus, peripheral, display, storage, networking, and media composites.
- Shared gate counters `share_count_sai*`, `share_count_disp`, `share_count_pdm`, and `share_count_nand`: preserve multi-clock gating semantics where one hardware gate bit backs several logical clocks.
- Registration helpers `imx_clk_hw_pll14xx`, `imx8m_clk_hw_composite*`, `imx8m_clk_hw_fw_managed_composite*`, `imx_clk_hw_gate4`, `imx_clk_hw_gate2_shared2`, and `imx_clk_hw_cpu`.

## Control Flow
- `imx8mm_clocks_probe()` allocates the onecell table, imports fixed external inputs from DT, and maps the Anatop register block first.
- It registers PLL ref-select muxes, PLL instances, bypass muxes, PLL output gates, fixed-rate SYS PLL roots, SYS PLL fixed-factor derivatives, and the clock-output pins.
- After mapping the CCM resource, it registers core composites for A53/M4/VPU/GPU, bus composites for fabric domains, AHB/IPG clocks, TF-A-managed DRAM clocks, and a long series of peripheral composites.
- It then builds the CCGR layer, where many peripheral roots are simple gates on top of the composite clocks and several blocks use shared-gate counters for IPG plus functional clocks.
- The probe finishes by creating helper clocks like `gpt_3m`, `dram_alt_root`, and the CPU clock wrapper, validating the table, registering the OF provider, and exposing UART aliases.

## Dependencies
- Uses `dt-bindings/clock/imx8mm-clock.h` IDs and two MMIO regions: an Anatop node found via compatible lookup and the platform CCM resource.
- Depends on the i.MX8M clock helper family from `"clk.h"` in addition to the generic clock framework.
- Includes a module parameter declaration for `mcore_booted`, but this file only exposes it; no logic in the probe path consults it.

## Integration Points
- Publishes the provider for compatible `"fsl,imx8mm-ccm"` through a platform driver.
- Interacts with TF-A-managed DRAM programming by using `imx8m_clk_hw_fw_managed_composite*` helpers and documenting that DRAM rates are manipulated outside the Linux clock framework.
- Calls `imx_register_uart_clocks()` to align serial-clock naming with consumer expectations.
- Consumers across storage, networking, display, CSI/DSI, audio, and timers depend on the composite names and CCGR gate names registered here.

## Risks
- The driver is an enormous register map encoded as helper calls; wrong offsets or parent tables can produce valid-looking but incorrect clocks.
- DRAM clocks are intentionally firmware-managed, so Linux-side assumptions about parent gating and cached rates are explicitly weakened.
- Shared gate groups for SAI, display, PDM, and NAND are sensitive to counter mismatches and could cause premature disablement if edited carelessly.
- The driver sets `suppress_bind_attrs = true` because removal is unsafe; that is a strong signal that partial teardown or reprobe can corrupt live devices.

## Test/Build Signals
- Table completeness is checked by `imx_check_clk_hws()`, and provider registration failure is reported with `"failed to register clks for i.MX8MM"`.
- Error cleanup runs `imx_unregister_hw_clocks()`, so probe-time issues should be observable rather than leaving a half-registered provider.
- Functional signals include working CPU clock creation, stable DRAM/IPG fabric clocks, expected UART alias registration, and correct shared behavior for SAI/PDM/display/NAND gates.
