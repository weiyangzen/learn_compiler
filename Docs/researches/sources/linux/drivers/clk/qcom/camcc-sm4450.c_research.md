# Research: sources/linux/drivers/clk/qcom/camcc-sm4450.c

## Purpose
This file defines the camera clock controller for Qualcomm SM4450. It describes the full CAM_CC clock tree for camera processing blocks, programs five platform PLLs, exposes reset lines and a top-level camera GDSC, and registers those resources with the Qualcomm clock-controller framework.

## Important APIs/Data Structures
- Five PLL sources are declared with `struct clk_alpha_pll`: four LUCID_EVO-style PLLs (`cam_cc_pll0`, `1`, `3`, `4`) and one RIVIAN_EVO PLL (`cam_cc_pll2`).
- `struct alpha_pll_config` instances carry hard-coded frequency programming values for each PLL. The comments identify nominal targets such as 1200 MHz, 600 MHz, and 960 MHz.
- Post-divider outputs use `struct clk_alpha_pll_postdiv`; this file exposes even outputs broadly and an odd output for `cam_cc_pll0`.
- `struct clk_rcg2` instances represent source generators for camera subsystems including BPS, CAMNOC, CCI, CRE, ICP, OPE, TFE, CSI PHY timers, and sensor MCLKs. Many use `clk_rcg2_shared_ops` with `CLK_SET_RATE_PARENT`.
- `struct clk_branch` entries provide gate clocks for each functional block.
- `struct gdsc cam_cc_camss_top_gdsc` models the top camera power domain with `POLL_CFG_GDSCR | RETAIN_FF_ENABLE`.
- `struct qcom_reset_map cam_cc_sm4450_resets[]` exposes block reset registers for BPS, CAMNOC, CAMSS top, CCI, CPAS, CRE, CSI PHYs, ICP, MCLKs, OPE, and TFE blocks.
- `struct qcom_cc_desc cam_cc_sm4450_desc` aggregates regmap config, clocks, resets, and GDSCs.

## Control Flow
1. The file statically declares the hardware model: VCO tables, PLL configurations, post-dividers, parent maps, rate tables, source RCGs, branch gates, the top GDSC, and reset mappings.
2. Parent maps encode mux selector values while `clk_parent_data` arrays bind those logical inputs to `bi_tcxo` or specific PLL outputs.
3. `cam_cc_sm4450_probe()` starts by mapping the register block with `qcom_cc_map()`.
4. Probe programs all five PLLs with type-specific helpers: `clk_lucid_evo_pll_configure()` for PLL0/1/3/4 and `clk_rivian_evo_pll_configure()` for PLL2.
5. Probe then calls `qcom_cc_really_probe()` to register every clock, reset, and GDSC described by `cam_cc_sm4450_desc`.
6. Device binding is controlled by OF match `"qcom,sm4450-camcc"` and the `camcc-sm4450` platform driver.

## Dependencies
- Qualcomm clock helper layers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT identifiers from `dt-bindings/clock/qcom,sm4450-camcc.h`.
- `regmap` for MMIO access; `cam_cc_sm4450_regmap_config` limits the addressable range to `0x16024`.
- The common clock framework and reset framework consume the objects registered by `qcom_cc_really_probe()`.

## Integration Points
- Supplies clocks for camera interconnect, sensor interfaces, OPE, TFE, ICP, CRE, and MCLK consumers via the `cam_cc_sm4450_clocks[]` table.
- Supplies reset controls to clients that use CAM_CC-managed block resets.
- Supplies the `cam_cc_camss_top_gdsc` power domain to camera power-management code.
- Uses parent-rate propagation heavily, meaning subsystem rate requests can bubble up into PLL programming choices.

## Risks
- The driver mixes multiple PLL implementations in one clock controller. Selecting the wrong configure helper or register type for a PLL would produce subtle runtime failures.
- Reset exposure is broad, so DT binding drift or wrong index ordering can break consumers even if the driver compiles.
- `clk_rcg2_shared_ops` is used in many places; changes to disable semantics can affect memory retention and shutdown ordering similarly to older CAM_CC drivers.
- The file is table-driven and large. A single bad mux value, wrong frequency-table parent, or mis-keyed register offset can affect only one camera path and be hard to detect without hardware coverage.
- Only one GDSC is modeled here, so other power dependencies are assumed to be outside this controller or implicit in hardware integration.

## Test/Build Signals
- Build signal: success requires the SM4450 DT binding header and Qualcomm clock helper APIs to match the declared clock/reset ids and PLL types.
- Probe-time signal: `qcom_cc_map()` must succeed and each PLL configure helper must be able to program its register block before `qcom_cc_really_probe()` runs.
- Registration signal: successful probe means clocks, resets, and the GDSC have all been accepted by the common frameworks through the descriptor.
- There are no in-file tests; practical validation is camera bring-up, clock rate negotiation, reset control operation, and power-domain behavior on SM4450 hardware.
