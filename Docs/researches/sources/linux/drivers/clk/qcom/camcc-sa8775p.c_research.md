# Research: sources/linux/drivers/clk/qcom/camcc-sa8775p.c

## Purpose
This file implements the camera clock controller for SA8775P and a closely related QCS8300 variant. It defines the camera PLLs, root clock generators, branch clocks, reset lines, and Titan-top power domain, then performs SoC-specific register remapping and always-on clock setup before registering the provider with the Qualcomm common clock framework.

## Important APIs and Data Structures
- The file defines five alpha PLL providers: Lucid EVO PLLs for `pll0`, `pll3`, `pll4`, and `pll5`, plus a Rivian EVO PLL for `pll2`. Post-dividers expose even and odd derivatives where the clock tree needs them.
- `parent_map` and `clk_parent_data` arrays connect the clock tree to four external roots (`iface`, `bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`) and to internal PLL outputs. The dedicated AO and sleep parents are notable because some exported clocks are intended to survive deeper power transitions.
- Many `clk_rcg2` instances define programmable sources for CAMNOC AXI, four CCI blocks, CPHY RX, CSI timers, CSID, fast/slow AHB, ICP, two IFEs, IFE Lite, IPE, two SFE Lite blocks, MCLK outputs, XO-derived clocks, and sleep clocks.
- `struct clk_branch` instances expose both consumer-facing clocks and internal fabric/support clocks such as `camnoc_dcd_xo`, `qdss_debug_xo`, and the Titan top accumulation shift clock.
- `cam_cc_titan_top_gdsc` is the sole power-domain object, but it uses retention flags and has a runtime-adjustable `gdscr` offset because the QCS8300 variant places that register differently.
- `cam_cc_sa8775p_clocks[]` is intentionally mutable. The probe path patches entries to `NULL` for resources absent on QCS8300 and inserts `cam_cc_titan_top_accu_shift_clk` only on that variant.
- Registration uses `qcom_cc_desc cam_cc_sa8775p_desc`, but the file bypasses the simple helper path and does an explicit `qcom_cc_map()` plus `qcom_cc_really_probe()` sequence.

## Control Flow
- Static data declarations build the full clock tree, reset map, and GDSC description.
- `cam_cc_sa8775p_probe()` enables runtime PM, resumes the device, and maps the register space with `qcom_cc_map()`.
- The probe then programs all PLLs explicitly with `clk_lucid_evo_pll_configure()` and `clk_rivian_evo_pll_configure()`. This is a key behavioral difference from the simpler QCS615 and Milos drivers.
- If the device is compatible with `"qcom,qcs8300-camcc"`, probe rewrites many `cmd_rcgr`, `halt_reg`, `enable_reg`, and `gdscr` offsets to match that variant’s layout. It also removes unsupported clocks from `cam_cc_sa8775p_clocks[]` by storing `NULL`, adds the Titan top accumulation shift clock, and sets specific branch registers always enabled with `qcom_branch_set_clk_en()`.
- The non-QCS8300 path still forces a small set of always-on clocks: CAMNOC XO, GDSC clock, and sleep clock.
- Finally, `qcom_cc_really_probe()` registers the adjusted descriptor and the driver drops the runtime-PM reference.

## Dependencies
- Dependencies include Linux runtime PM APIs, Linux clock-provider infrastructure, and Qualcomm clock-controller helper headers such as `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- The public ID contract comes from `<dt-bindings/clock/qcom,qcs8300-camcc.h>`, even though the file also serves `"qcom,sa8775p-camcc"`.
- Probe depends on Qualcomm shared helpers: `qcom_cc_map()`, `qcom_cc_really_probe()`, `qcom_branch_set_clk_en()`, and the Evo PLL configuration helpers.
- External DT/firmware must supply the iface, TCXO, AO TCXO, and sleep-clock parents referenced through the `DT_*` indices.

## Integration Points
- This driver is shared across two related SoCs, so its biggest integration point is the compatibility-based patch-up logic inside probe. Consumers see one logical binding API while the driver adapts internal register coordinates and clock presence by compatible string.
- Camera clients integrate through clocks for CAMNOC, CPAS, CSID, ICP, IFE0/1, IFE Lite, IPE, SFE Lite 0/1, CCI 0..3, CSI PHY timers, and sensor MCLK outputs.
- Always-on support clocks such as CAMNOC XO, GDSC clock, and sleep clock are explicitly forced on because other camera blocks depend on them being present outside ordinary leaf clock voting.
- The single Titan top GDSC integrates with subsystem-wide power control rather than per-engine genpd slices.

## Risks
- The mutable descriptor pattern is powerful but fragile. Probe-time rewrites to register offsets and clock table contents must remain internally consistent; otherwise the shared descriptor can describe a partially impossible topology.
- Because the same file serves both SA8775P and QCS8300, future maintenance can easily regress one variant while fixing the other if offset changes are not mirrored in the conditional patch block.
- Several clocks are forced on by direct register writes rather than ordinary framework votes. That makes bring-up reliable, but it creates hidden power assumptions that are easy to overlook during refactoring.
- `cam_cc_sa8775p_clocks[CAM_CC_TITAN_TOP_ACCU_SHIFT_CLK]` is `NULL` by default and becomes valid only for QCS8300. Consumer expectations must stay aligned with that variant-specific export behavior.

## Test/Build Signals
- Build-time validation includes successful compilation against runtime-PM APIs and the QCS8300 camera binding header used by both compatibles.
- Probe success depends on runtime PM resume, successful regmap mapping, explicit PLL configuration calls, and `qcom_cc_really_probe()` completing.
- Runtime signals include correct variant-specific clock presence, working register offsets on both compatibles, and stable operation of the always-enabled CAMNOC XO, GDSC, and sleep support clocks.
