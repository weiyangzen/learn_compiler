# Research: sources/linux/drivers/clk/imx/clk-imx93.c

**Purpose**
- Implements the CCM clock provider for i.MX93 and i.MX91 using one shared file with platform masks.
- Builds root composites, CCGR gates, fixed PLL-derived clocks, and the A55 CPU clock, then exports them to DT consumers.

**Important APIs/Data Structures**
- `root_array[]` describes root clocks with ID, name, register offset, parent selector class, flags, and platform mask.
- `ccgr_array[]` describes gates with parent names, register offsets, optional shared reference counters, and platform masks.
- The probe stores everything in `clk_hw_onecell_data`, using shared counters such as `share_count_sai*`, `share_count_mub`, `share_count_pdm`, and `share_count_spdif`.

**Control Flow**
- `imx93_clocks_probe()` allocates the onecell table, fetches oscillator inputs from DT, and installs hard-coded fixed sys PLL PFD clocks.
- It maps the `fsl,imx93-anatop` node and creates the ARM, audio, and video PLLs through fractional GPPLL helpers.
- It then maps the CCM block, iterates `root_array[]` and `ccgr_array[]` with platform filtering, creates the A55 select/core clocks, validates the table, registers the provider, and registers UART clocks.

**Dependencies**
- Depends on `clk.h` helper constructors such as `imx93_clk_composite_flags()`, `imx93_clk_gate()`, and `imx_clk_hw_cpu()`.
- Uses `imx93-clock.h` IDs and match data flags `PLAT_IMX93` and `PLAT_IMX91`.

**Integration Points**
- Exposes clocks through `of_clk_add_hw_provider()` to all i.MX93/i.MX91 DT consumers.
- The platform-mask model lets one source file describe both the superset clock tree and chip-specific subsets.

**Risks**
- Shared gates rely on the optional `shared_count` pointers being correct; a wrong association changes enable semantics for multiple clocks.
- Several clocks are represented by fixed nominal rates rather than live hardware readers, so any silicon or firmware change in those PLL/PFD assumptions requires code updates.
- Mixed i.MX91/i.MX93 data in one table increases the risk of stale platform masks or duplicate entries.

**Test/Build Signals**
- Built as a platform driver matched by `fsl,imx93-ccm` and `fsl,imx91-ccm`.
- Runtime verification is successful registration of the provider plus correct peripheral and CPU clock operation on both platform variants.
