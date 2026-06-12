# Research: sources/linux/drivers/clk/imx/clk-imx8mn.c

## Purpose
Implements the main i.MX8MN clock controller driver. It follows the same broad pattern as the 8MM driver but reflects the Nano-specific mix of PLLs, GPU/M7 topology, camera/display roots, and peripheral inventory.

## Important APIs/Data Structures
- `clk_hw_data` and `hws` indexed by `IMX8MN_CLK_*`: single published registry of all clocks exported by this driver.
- Parent tables `imx8mn_*_sels`: define source choices for cores, buses, camera/display, audio, storage, serial, timers, and miscellaneous roots.
- Shared counters `share_count_sai*`, `share_count_disp`, `share_count_pdm`, and `share_count_nand`: model logical clocks that collapse onto shared hardware gate bits.
- Helper families `imx_clk_hw_pll14xx`, `imx8m_clk_hw_composite*`, `imx8m_clk_hw_fw_managed_composite*`, `imx_clk_hw_gate4`, `imx_clk_hw_gate2_shared2`, and `imx_clk_hw_cpu`.

## Control Flow
- `imx8mn_clocks_probe()` allocates the onecell table, imports external oscillators/ext clocks from DT, and maps the Anatop block.
- It registers PLL reference muxes, PLLs, bypass muxes, output gates, fixed SYS PLL roots and derivatives, and `clkout1/clkout2`.
- After mapping the CCM block, it registers core composites for A53, M7, GPU core, and GPU shader, then bus composites for AXI/NOC/AHB/audio/display/USB domains.
- DRAM core selection and firmware-managed DRAM composites are created before the long list of peripheral composites for display pixel, SAI/SPDIF, ENET, NAND/QSPI/USDHC, serial buses, USB refs, timers, CSI/DSI, camera pixel, PDM, and SAI7.
- The CCGR section gates those roots out to consumers, again using shared counters where one bit drives multiple related logical clocks.
- The probe ends by creating helper fixed-factor clocks, wrapping the CPU clock, validating the table, registering the OF provider, and registering UART clocks.

## Dependencies
- Uses `dt-bindings/clock/imx8mn-clock.h` clock IDs.
- Requires the `"fsl,imx8mn-anatop"` node for PLL registers and the platform resource for CCM registers.
- Depends on the generic CCF plus i.MX8M-specific helper implementations from `"clk.h"`.

## Integration Points
- Exposes the clock tree through the `"fsl,imx8mn-ccm"` platform driver.
- Integrates with TF-A-managed DRAM programming using the firmware-managed composite helpers and the critical DRAM-core mux.
- Calls `imx_register_uart_clocks()` for serial clock naming consistency.
- Serves downstream camera, display, audio, networking, storage, and timer drivers through the composite and CCGR roots declared here.

## Risks
- The file encodes SoC topology through a very large set of parent tables and raw register offsets; topology bugs are easy to introduce and hard to localize.
- Shared-gate accounting around display/camera, PDM, SAI, and NAND must stay aligned with the underlying CCGR bit usage.
- The DRAM and CPU clock sections are especially sensitive because both are marked critical or connected to firmware-managed state.
- Like the related 8M drivers, bind attributes are suppressed because safe driver removal is not supported.

## Test/Build Signals
- Successful probe depends on both MMIO mappings, complete `hws[]` population, and successful `of_clk_add_hw_provider()`; the driver logs an explicit failure message otherwise.
- `imx_check_clk_hws()` is the local completeness check before provider publication.
- Runtime signals include valid A53 CPU clock creation, stable DRAM/core fabric behavior, working camera/display roots, and correct shared-gate behavior for audio and display domains.
