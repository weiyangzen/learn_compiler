# Research: sources/linux/drivers/clk/qcom/camcc-milos.c

## Purpose
This file implements the Qualcomm camera clock controller driver for the Milos platform. It describes the CAM_CC clock tree, reset lines, and the single CAMSS top power domain, then hands those resources to the common Qualcomm clock-controller framework so camera consumers can request clocks, resets, and power sequencing through DT bindings.

## Important APIs and Data Structures
- `struct clk_alpha_pll`, `struct clk_alpha_pll_postdiv`, and `struct alpha_pll_config` model seven Milos PLLs and their post-dividers. The file mixes Lucid OLE and Rivian EVO PLL types to generate the high-rate parents used by the camera fabric and engines.
- `struct clk_rcg2` instances plus `freq_tbl` tables define programmable root clock generators for functional blocks such as BPS, CRE, OPE, TFE, CCI, MCLK, CAMNOC AXI, sleep, and XO-derived sources.
- `struct clk_branch` instances expose on/off gate clocks for leaf consumers. Several branches use `BRANCH_HALT_VOTED` or `BRANCH_HALT_DELAY`, which indicates that some leaf clocks participate in shared or delayed halt logic rather than simple single-owner gating.
- Parent selection is expressed through `parent_map` and `clk_parent_data` arrays. Milos uses both DT-supplied roots (`bi_tcxo`, `sleep_clk`, `iface`) and internally generated PLL outputs.
- `struct gdsc cam_cc_camss_top_gdsc` defines the only power domain in this file. It enables polling and FF retention, which is consistent with a camera subsystem block that must retain state across low-power transitions.
- `cam_cc_milos_clocks[]`, `cam_cc_milos_resets[]`, `cam_cc_milos_gdscs[]`, and `cam_cc_milos_plls[]` are the main exported resource tables. `cam_cc_milos_driver_data` additionally marks critical CBCR registers that the common driver should keep enabled.
- The integration surface to the framework is `struct qcom_cc_desc cam_cc_milos_desc`, which sets `use_rpm = true` and provides the regmap configuration and resource tables to the shared probe path.

## Control Flow
- File scope statics first define PLLs, post-dividers, parent maps, frequency tables, RCGs, and branch clocks. This builds the entire CAM_CC topology declaratively.
- A large `cam_cc_milos_clocks[]` array maps DT clock IDs from `qcom,milos-camcc.h` to concrete `clk_regmap` providers. Resets and the top-level GDSC are mapped similarly.
- `cam_cc_milos_probe()` does not perform custom register programming. It delegates directly to `qcom_cc_probe()`, which uses `cam_cc_milos_desc` and `cam_cc_milos_driver_data` to map registers, register clocks, expose resets, and manage RPM-aware behavior.
- The driver binds via the `"qcom,milos-camcc"` compatible string and is registered with `module_platform_driver()`.

## Dependencies
- Linux common clock framework types come from `linux/clk-provider.h` and Qualcomm helper headers such as `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- DT integration depends on `<dt-bindings/clock/qcom,milos-camcc.h>` for the public clock/reset ID contract.
- The probe path relies on Qualcomm shared helpers, especially `qcom_cc_probe()`, the `qcom_cc_desc` format, and alpha PLL registration support.
- The declared parent inputs require external providers for `bi_tcxo`, `sleep_clk`, and `iface`.

## Integration Points
- Device tree consumers reference clocks and resets through the Milos CAM_CC binding indices. The order-sensitive comments and array layout matter because the exported IDs must stay aligned with the binding header.
- Camera subsystem blocks such as BPS, CRE, OPE, and TFE instances integrate through the branch clocks and RCGs defined here. MCLK outputs integrate with image sensor drivers, while CAMNOC and CPAS-related clocks integrate with the camera interconnect and bus protection path.
- The top GDSC integrates with generic power-domain consumers and with any camera blocks that need CAMSS-top power enablement before their branch clocks can run.
- `use_rpm = true` means runtime interaction is expected with an RPM-managed environment rather than only raw register programming.

## Risks
- This driver is almost entirely declarative, so incorrect offsets, parent maps, or frequency tables would silently misroute rates or gate the wrong hardware block. The long `cam_cc_milos_clocks[]` table is especially sensitive to binding/index drift.
- The two critical CBCRs (`CAM_CC_GDSC_CLK` and `CAM_CC_SLEEP_CLK`) are manually identified. If those offsets ever change without updating `cam_cc_milos_critical_cbcrs[]`, suspend or bring-up behavior could regress.
- Mixed PLL families increase maintenance risk because the chosen ops and register layouts must stay consistent with each PLL instance’s hardware type.
- Only one GDSC is modeled. If subordinate blocks acquire independent power domains later, the current structure may under-describe power dependencies.

## Test/Build Signals
- Build-time signal comes from successful compilation against Qualcomm clock framework headers and the Milos DT binding header; the file has no private helper functions whose behavior is unit-tested locally.
- Probe success is gated by `qcom_cc_probe()` completing resource registration for the `"qcom,milos-camcc"` compatible.
- Runtime signals include correct exposure of CAM_CC clocks/resets to consumers, proper operation of CAMSS top GDSC polling, and stability of always-needed GDSC/sleep CBCRs identified in `cam_cc_milos_driver_data`.
