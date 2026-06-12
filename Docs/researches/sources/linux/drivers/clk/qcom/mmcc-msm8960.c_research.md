# Research: sources/linux/drivers/clk/qcom/mmcc-msm8960.c

## Purpose
This file implements the multimedia clock controller for MSM8960 and the closely related APQ8064 variant. It defines PLLs, muxes, dynamic and fixed RCGs, branch gates, and reset lines for camera, DSI, HDMI/TV, display, graphics, imaging, video codec, and bus fabric blocks, then selects either an MSM8960 or APQ8064 descriptor at probe time.

## Important APIs and data structures
- `struct clk_pll pll2` and `pll15`, plus `pll15_config`, provide SoC-local PLL sources used by graphics and multimedia clocks.
- `struct clk_rcg`, `struct clk_dyn_rcg`, and `struct clk_branch` instances define most sources and leaf gates. Dynamic RCGs are used for blocks such as `gfx2d*`, `gfx3d`, `mdp`, `vcap`, and `vcodec`.
- `struct clk_pix_rdi` is a file-local custom clock wrapper for CSI pixel/RDI muxes. Its custom ops `clk_ops_pix_rdi`, `pix_rdi_set_parent()`, and `pix_rdi_get_parent()` implement a two-stage glitch-free mux sequence not covered by standard helpers.
- `mmcc_msm8960_clks[]` and `mmcc_apq8064_clks[]` export different clock inventories, while `mmcc_msm8960_resets[]` and `mmcc_apq8064_resets[]` capture variant-specific reset maps.
- `mmcc_msm8960_desc` and `mmcc_apq8064_desc` package each variant’s clock/reset tables with the matching regmap limits.

## Control flow
1. Static initializers define parent maps, frequency tables, source generators, branch clocks, and reset entries.
2. Device-tree match data chooses `mmcc_msm8960_desc` or `mmcc_apq8064_desc`.
3. `mmcc_msm8960_probe()` checks the matched descriptor before registration.
4. For APQ8064, probe mutates the shared `gfx3d_src` definition to use `clk_tbl_gfx3d_8064`, `gfx3d_8064_init`, and the PLL15-capable parent map.
5. Probe maps registers with `qcom_cc_map()`, programs `pll15` using `clk_pll_configure_sr()`, and finalizes registration with `qcom_cc_really_probe()`.
6. Clock consumers later exercise standard clk ops, except CSI pixel/RDI selectors which route through the custom `pix_rdi_*` ops. `pix_rdi_set_parent()` temporarily enables all possible parent clocks, toggles two mux registers in sequence with `udelay(1)` gaps, then disables the temporary enables.

## Dependencies
- Linux clock, delay, and regmap APIs plus Qualcomm common clock helpers from `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, and `reset.h`.
- DT binding indices from `dt-bindings/clock/qcom,mmcc-msm8960.h` and `dt-bindings/reset/qcom,mmcc-msm8960.h`.
- External parent clocks referenced by firmware names such as `pxo`, `pll8_vote`, `pll3`, `dsi*pll`, `hdmi_pll`, and `lvdspll`.
- Variant matching through OF data is central: one source file serves both MSM8960 and APQ8064.

## Integration points
- Exposes the MMCC as the primary multimedia clock/reset provider for MSM8960-family boards.
- Bridges multiple display output paths: DSI byte/esc/pixel clocks, HDMI/TV clocks, and APQ8064-only LVDS/VCAP related pieces.
- Camera integration is deeper than a simple gate tree because CSI pixel/RDI clocks have custom parent-switching semantics shared across CSI0/1/2 sources.
- Graphics integration differs by compatible string: APQ8064 adds PLL15-backed `gfx3d` handling and a larger clock/reset surface than baseline MSM8960.

## Risks
- Probe mutates shared static objects for the APQ8064 path. That is normal in single-driver init, but it makes the effective configuration order-sensitive and less obviously immutable.
- The custom `clk_pix_rdi` parent-switch logic depends on enabling all parents and on specific timing delays; a bad assumption there could cause transient CSI glitches that are hard to diagnose.
- The driver relies on many external PLL providers and display PHY clocks by `fw_name`; missing providers will break mux parenting or rate propagation.
- Descriptor separation is manual. If a clock or reset is added to one variant and not the other, users can get silent feature skew.
- Reset names show legacy spelling inconsistencies such as `MSSS_IMEM_*` and `SMMU_GFX3D_ABH_RESET`; those are binding-facing details and should not be “cleaned up” casually.

## Test/build signals
- Kernel build integration is conventional: OF match table, platform driver wrapper, and module metadata are present.
- The file’s strong compile-time signal is whether enum indices from binding headers still align with the `*_clks[]` and `*_resets[]` arrays for both descriptors.
- Runtime validation centers on successful probe, correct APQ8064 descriptor switching, and stable parent switching for CSI pixel/RDI clocks.
- There are no dedicated tests in the file; practical verification comes from camera, display, graphics, and video subsystems being able to request and program these clocks without timeout or mux-switch instability.
