# Research: sources/linux/drivers/clk/qcom/camcc-sm8450.c

## Purpose
This file implements the CAM_CC driver for the SM8450 family, covering both SM8450 and the closely related SM8475 variant. It describes a larger camera clock topology than SM8250, adding more PLLs, more imaging pipelines, SFE domains, QDSS debug clocks, and a variant-specific probe path that rewrites PLL metadata when the compatible string selects SM8475.

## Important APIs/Data Structures
- Two small enums establish DT parent indices (`DT_IFACE`, `DT_BI_TCXO`, `DT_BI_TCXO_AO`, `DT_SLEEP_CLK`) and internal parent selectors used in `parent_map` tables.
- Nine `struct clk_alpha_pll` objects plus their post-dividers represent the programmable high-frequency sources. The file uses both Lucid Evo and Rivian families, with alternative `struct alpha_pll_config` data for SM8475.
- The SM8475-specific `struct clk_init_data` objects, such as `sm8475_cam_cc_pll0_out_even_init`, let probe switch post-divider ops and metadata from Lucid Evo to Lucid Ole style handling.
- `struct parent_map`, `struct clk_parent_data`, and `struct freq_tbl` arrays define the root-source topology for BPS, CAMNOC, CCI, CSID, IFE0/1/2, IFE Lite, IPE NPS, QDSS debug, SFE0/1, sleep, and XO-derived sources.
- `struct clk_branch` instances expose the leaf gates. The driver also adds CPAS-facing branch clocks, separating some core functional clocks from bus or fast-AHB support paths.
- `cam_cc_sm8450_plls[]` and `cam_cc_sm8450_critical_cbcrs[]` are collected into `struct qcom_cc_driver_data`, which allows generic probe code to handle PLL registration and keep critical CBCRs enabled.
- `struct gdsc` defines nine power domains: `bps`, `ipe_0`, `sbi`, `ife_0`, `ife_1`, `ife_2`, `sfe_0`, `sfe_1`, and `titan_top`.
- `struct qcom_cc_desc cam_cc_sm8450_desc` binds clocks, resets, GDSCs, `use_rpm = true`, and driver data into the shared Qualcomm clock-controller probe path.

## Control Flow
The static portion of the file constructs a variant-capable clock tree:
1. PLLs are declared with default SM8450 register type, VCO table, post-divider layout, and config structures.
2. Parent maps and frequency tables define how each `clk_rcg2` selects between `bi_tcxo`, `sleep_clk`, AO variants, and specific PLL outputs.
3. Branch clocks, resets, and GDSCs describe the register-level control surface exported to the rest of the kernel.
4. Driver data aggregates PLL pointers and a critical CBCR list so common code can perform family-wide registration tasks.

`cam_cc_sm8450_probe()` adds the file’s main dynamic behavior:
1. It checks `of_device_is_compatible(..., "qcom,sm8475-camcc")`.
2. For SM8475 only, it mutates PLL register layouts, VCO tables, post-divider init blocks, and `config` pointers to the SM8475-specific forms.
3. It then calls `qcom_cc_probe(pdev, &cam_cc_sm8450_desc)`, which uses the descriptor and driver data to map registers, program PLLs, register clocks and resets, and preserve critical clocks.

The key control-flow distinction from SM8250 is that this file delegates probe sequencing to the generic helper and uses runtime mutation to retarget the static data model for SM8475.

## Dependencies
- Linux clock/provider, module, platform, and regmap infrastructure.
- Qualcomm dt-binding contract: `<dt-bindings/clock/qcom,sm8450-camcc.h>`.
- Qualcomm internal helpers: `clk-alpha-pll.h`, `clk-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Shared helper routines and data from the Qualcomm clock framework, especially `qcom_cc_probe()`, `clk_alpha_pll_regs[...]`, and the ops tables for Lucid Evo and Lucid Ole post-dividers.

## Integration Points
- Device tree compatibility covers both `"qcom,sm8450-camcc"` and `"qcom,sm8475-camcc"`.
- Parent clock acquisition uses indexed DT parents rather than only firmware names, which makes the DT binding order part of the ABI.
- `cam_cc_sm8450_clocks[]`, `cam_cc_sm8450_resets[]`, and `cam_cc_sm8450_gdscs[]` must stay consistent with the dt-binding IDs consumed by camera, CPAS, debug, and sensor drivers.
- `use_rpm = true` indicates this controller integrates with runtime power-management expectations in the shared Qualcomm clock framework.
- `cam_cc_sm8450_critical_cbcrs[]` marks `CAM_CC_GDSC_CLK` as critical, preventing probe or later clock management from accidentally disabling a required fabric clock.

## Risks
- Probe mutates global static clock objects for SM8475. That is efficient, but any future reuse assumptions or concurrent multi-instance expectations would be unsafe.
- The SM8475 branch depends on updating several related fields per PLL: register layout, post-divider init, VCO table, and config pointer. Missing one field would produce a partially converted clock tree.
- The DT-parent index scheme is fragile. Reordering DT parent expectations without updating the driver breaks parent resolution even when names stay the same.
- This file has a broad functional surface area, including CPAS, SFE, QDSS, and multiple IFEs. Array/index mistakes can misbind many different consumers.
- `use_rpm = true` and the critical CBCR list mean integration bugs may appear as suspend/resume or power-collapse failures rather than simple probe-time breakage.

## Test/Build Signals
- Build signal: successful compilation requires the SM8450 dt-binding header and Qualcomm helper headers, including `clk-regmap-mux.h` and `clk-pll.h`, which are not present in the SM8250 variant.
- Variant signal: probing with `"qcom,sm8475-camcc"` should exercise the compatibility branch and still register the full clock tree through `qcom_cc_probe()`.
- Critical-clock signal: `CAM_CC_GDSC_CLK` should remain enabled as a protected CBCR after registration.
- Power-domain signal: GDSCs for `ife_2`, `sfe_0`, and `sfe_1` are new relative to SM8250, so successful runtime enable/disable of those domains is a direct indicator that the descriptor and power-domain arrays are wired correctly.
