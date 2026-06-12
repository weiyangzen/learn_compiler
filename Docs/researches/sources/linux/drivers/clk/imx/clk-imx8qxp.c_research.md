# Research: sources/linux/drivers/clk/imx/clk-imx8qxp.c

**Purpose**
- Implements the top-level SCU-backed clock provider for i.MX8QXP family parts, including i.MX8QXP, i.MX8QM, and i.MX8DXL variants through match data.
- Defines the logical SoC clock graph by naming SCU clocks, muxes, dividers, and GPR-controlled gates that sit on top of the firmware-managed clock service.

**Important APIs/Data Structures**
- Uses parent-name arrays such as `dc0_sels`, `hdmi_sels`, and `mipi*_sels` to describe firmware-visible mux choices.
- Builds clocks with `imx_clk_scu()`, `imx_clk_scu2()`, `imx_clk_divider_gpr_scu()`, `imx_clk_mux_gpr_scu()`, and `imx_clk_gate_gpr_scu()`.
- Selects a resource whitelist through `const struct imx_clk_scu_rsrc_table *rsrc_table` match data.

**Control Flow**
- `imx8qxp_clk_probe()` calls `imx_clk_scu_init()` first so the SCU IPC handle, resource filtering, and power-domain node are ready.
- It then instantiates a large catalog of clocks for CPU, LSIO, DMA, connectivity, display, MIPI/LVDS, CSI, PI, GPU, CM4, and HDMI resources.
- Once registration is complete it exposes the clocks through `of_clk_add_hw_provider()` using `imx_scu_of_clk_src_get()`, and unregisters on failure.
- Module initialization registers this driver and separately registers the SCU child driver via `imx_clk_scu_module_init()`.

**Dependencies**
- Depends on the SCU clock core in `clk-scu.c` and on resource tables from `clk-imx8qxp-rsrc.c` and `clk-imx8qm-rsrc.c`.
- Uses `dt-bindings/firmware/imx/rsrc.h` for resource IDs and device-tree compatible strings for part selection.

**Integration Points**
- This file is the policy layer that maps board-visible clock names onto SCU resource IDs and clock types.
- It feeds the same `imx_scu_clks` registry later used by DT clock consumers and by SCU GPR helper clocks.

**Risks**
- The file depends on firmware semantics for parent indexes, rate setting, and resource ownership, so mismatches with SCFW/SCMI behavior are hard failures.
- Large manual registration lists are error-prone; for example, duplicate or mistyped names can hide subtle wiring mistakes.
- Part-specific behavior is mixed in one file, so an incorrect `plat`/compatible assumption can register clocks that do not exist on a given chip.

**Test/Build Signals**
- Build integration is through `module_init()/module_exit()` rather than `module_platform_driver()` because the SCU child driver must also be registered.
- Runtime success requires both platform-driver probe and successful SCU IPC operations during clock creation.
- There are no unit tests here; the practical signal is a stable provider plus working consumers across the major subsystems listed above.
