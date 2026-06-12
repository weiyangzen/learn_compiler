# Research: sources/linux/drivers/clk/imx/clk-imx8mq.c

**Purpose**
- Implements the main Common Clock Framework provider for the i.MX8MQ CCM and Anatop blocks.
- Builds the SoC clock tree from external oscillators through PLLs, composite roots, shared gates, and the final CPU clock, then publishes them with `of_clk_add_hw_provider()`.

**Important APIs/Data Structures**
- Uses `struct clk_hw_onecell_data *clk_hw_data` and `struct clk_hw **hws` as the indexed clock registry keyed by `dt-bindings/clock/imx8mq-clock.h`.
- Relies heavily on helper constructors from `clk.h`, including `imx_clk_hw_sscg_pll()`, `imx8m_clk_hw_composite*()`, `imx_clk_hw_gate*()`, and `imx_clk_hw_cpu()`.
- Uses shared reference counters such as `share_count_sai*`, `share_count_dcss`, and `share_count_nand` for gates that expose multiple logical clocks over one hardware enable bit.

**Control Flow**
- `imx8mq_clocks_probe()` allocates the onecell table, fetches fixed input clocks from DT, maps the Anatop node, and registers PLL reference selectors, PLLs, bypass paths, and monitor clocks.
- It then maps the CCM resource, creates core, bus, IP, divider, and gate clocks in large static batches, including firmware-managed DRAM paths and shared root gates.
- The probe validates the table with `imx_check_clk_hws()`, registers the provider, and finally calls `imx_register_uart_clocks()`.

**Dependencies**
- Depends on the `fsl,imx8mq-anatop` compatible node plus the platform CCM register resource.
- Pulls in generic CCF support from the Linux clock framework and many i.MX-specific helper implementations from `clk.h`.
- Uses clock IDs and naming contracts from `imx8mq-clock.h`.

**Integration Points**
- Exposes the entire clock tree to DT consumers through `of_clk_hw_onecell_get`.
- Reuses shared PLL and composite implementations from sibling files such as `clk-sscg-pll.c`, `clk-pll14xx.c`, and generic gate/divider helpers.
- Coordinates with firmware-managed DRAM clocks and with runtime consumers such as cpufreq, serial, PCIe, USDHC, display, and media blocks.

**Risks**
- The file is table-heavy and index-heavy; any mismatch between `IMX8MQ_CLK_*` IDs, parent arrays, and constructor order can silently wire the wrong clock.
- Shared gate counters mean enable/disable behavior is correctness-sensitive; a bad counter association can break multiple logical clocks at once.
- DRAM clocks are explicitly marked firmware-managed, so software assumptions about caching or parent gating can diverge from actual hardware state.

**Test/Build Signals**
- Build-time signal is the `module_platform_driver(imx8mq_clk_driver)` registration guarded by the `fsl,imx8mq-ccm` match table.
- The file includes explicit validation via `imx_check_clk_hws()` and clean-up via `imx_unregister_hw_clocks()` on probe failure.
- There are no selftests here; practical verification is successful probe, valid clock tree registration, and peripheral bring-up on i.MX8MQ boards.
