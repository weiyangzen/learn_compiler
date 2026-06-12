# Research: sources/linux/drivers/clk/imx/clk-imx6q.c

## Purpose
This file implements the clock driver for the i.MX6Q/DL/QP family. It builds a large `clk_hw` tree covering PLLs, PFDs, buses, multimedia domains, ENET, PCIe/SATA references, and shared peripheral gates, while also handling several SoC- and revision-specific clocking hazards that cannot be expressed as simple static topology.

## Important APIs/data structures
- `static struct clk_hw **hws` and `static struct clk_hw_onecell_data *clk_hw_data`: exported hardware-clock registry indexed by `IMX6QDL_*` IDs.
- Divider tables `clk_enet_ref_table`, `post_div_table`, and `video_div_table`: encode hardware-specific post-divider values.
- Share-count variables such as `share_count_esai`, `share_count_asrc`, `share_count_spdif`, and `share_count_mipi_core_cfg`: coordinate shared CCGR gates exposed as multiple logical clocks.
- Helper routines:
  - `ldb_di_sel_by_clock_id()` and `of_assigned_ldb_sels()`: translate DT assigned-clock parents into LDB mux selections.
  - `pll6_bypassed()`: inspects DT assignments to determine whether PLL6 should be modeled as bypassed.
  - `mmdc_ch1_disable()` / `mmdc_ch1_reenable()`: temporarily reroute memory clocking so LDB mux programming can proceed safely.
  - `init_ldb_clks()`: performs glitch-avoidant multi-step LDB parent switching.
  - `disable_anatop_clocks()`: gates unused PFDs and disables PLL5 before the tree is rebuilt.
  - `imx6q_obtain_fixed_clk_hw()`: obtains named fixed clocks from DT or synthesizes fallbacks.
- Registration helpers from `clk.h`, including `imx_clk_hw_pllv3`, `imx_clk_hw_pfd`, `imx_clk_hw_busy_divider`, `imx_clk_hw_mux_ldb`, `imx_clk_gpr_mux`, and `imx_clk_hw_gate2_shared`.

## Control flow
The driver begins by declaring parent arrays and helper tables, then uses compatibility checks like `clk_on_imx6q()`, `clk_on_imx6qp()`, and `clk_on_imx6dl()` to branch on hardware shape. `imx6q_clocks_init()` allocates the onecell container, obtains fixed inputs, maps `anatop` and CCM register blocks, and adjusts divider tables for i.MX6Q revision 1.0 where AV post-dividers are broken.

It then registers PLL bypass sources, PLL outputs, pseudo USBPHY gates, ENET/PCIe/SATA reference clocks, LVDS input/output gates, PFDs, fixed-factor derivatives, and post-dividers. The CCM-side topology follows next: top-level muxes, bus muxes, multimedia selectors, LDB/IPU display routing, many dividers, busy dividers for ARM/AHB/AXI/MMDC paths, and a very large CCGR gate set.

Special sequencing happens mid-initialization. The driver gates unused `anatop` branches with `disable_anatop_clocks()`, masks MMDC handshakes with `imx_mmdc_mask_handshake(base, 1)`, and either programs LDB muxes through `init_ldb_clks()` then registers them read-only, or registers normal writable muxes on i.MX6QP. After the tree is complete, it validates with `imx_check_clk_hws`, exports the hardware provider, sets default parent relationships for display, ENFC, CLKO, SPDIF, ENET reference, LVDS/PCIe, and GPU clocks, and optionally enables USB PHY gates when `CONFIG_USB_MXS_PHY` is built.

## Dependencies
- Clock framework and provider headers from the Linux kernel.
- Device tree helpers including phandle parsing, compatible checks, and MMIO mapping.
- `linux/mfd/syscon/imx6q-iomuxc-gpr.h` for ENET reference GPR mux programming.
- SoC revision logic from `soc/imx/revision.h`.
- Clock IDs from `dt-bindings/clock/imx6qdl-clock.h`.
- Internal helper layer in `clk.h`, especially busy-divider, fixup-divider, shared-gate, and GPR-mux utilities.
- Kconfig-controlled behavior for `CONFIG_USB_MXS_PHY` and `CONFIG_PCI_IMX6`.

## Integration points
- Publishes the clock tree with `of_clk_add_hw_provider(np, of_clk_hw_onecell_get, clk_hw_data)`.
- Registers `enet_ref` with `clk_hw_register_clkdev` for consumers that still use clkdev lookup.
- Reads DT `assigned-clocks` and `assigned-clock-parents` to honor preconfigured LDB selections.
- Programs the `iomuxc-gpr` syscon through `imx_clk_gpr_mux` for ENET reference source selection.
- Calls `imx_register_uart_clocks()` so serial code can find UART clocks without DT consumers handling all aliases.
- Exposes many parent defaults and rates that downstream IP blocks assume at boot, especially CLKO, ENFC, GPU, IPU display paths, and ENET reference routing.

## Risks
- LDB clock changes are explicitly glitch-sensitive; the file contains a multi-step workaround that can fail if DT, current hardware state, or MMDC parent selection are inconsistent.
- PLL6 bypass is modeled as effectively static because one bypass bit feeds multiple branches; changing that assumption later would invalidate the registered divider relationships.
- i.MX6Q/DL/QP divergence is extensive, so refactors can easily break one family while fixing another.
- Several warnings are informational only (`pr_notice`, `pr_warn`, `pr_err`) and initialization often continues after degraded conditions, so failures may surface only in later display, PCIe, or memory-adjacent subsystems.
- Default GPU and display parent selection is policy-heavy and tuned to avoid overspeed; careless rate changes can violate published SoC limits.

## Test/build signals
- Registration is wired into boot through `CLK_OF_DECLARE(imx6q, "fsl,imx6q-ccm", imx6q_clocks_init)`.
- Internal sanity checks include `imx_check_clk_hws`, `WARN_ON`, and explicit error paths for invalid LDB assignments.
- Conditional runtime behavior depends on DT content and Kconfig options, so build success alone does not validate all branches.
- Functional verification signals are boot-time parent/rate programming, absence of LDB glitch warnings, successful USB PHY gate enables, and successful probe of display, ENET, PCIe/SATA, and multimedia consumers on each supported SoC variant.
