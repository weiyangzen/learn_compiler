# Research: sources/linux/drivers/clk/qcom/camcc-x1e80100.c

## Purpose
This file implements the X1E80100 camera clock controller. It serves the same role as the SM8650 and SM8750 sources: define the camera subsystem’s clocks, resets, and power domains as static data for the Qualcomm common clock framework. The file describes how camera clients reach reference clocks, PLL outputs, rate generators, gate clocks, resets, and GDSCs on this SoC.

Within this subset, X1E80100 looks like a narrower configuration than SM8650. It still includes BPS, IFE, IPE, and SFE blocks under a Titan top domain, but it has fewer total PLLs, fewer GDSCs, fewer CSI/MCLK branches than SM8650’s larger graph, and no OFE/TFE split like SM8750. That makes it useful as a middle point between the other two variants.

## Important APIs/Data Structures
The file is built from the standard Qualcomm CAMCC descriptor pieces:

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define seven PLLs: a mix of Lucid OLE and Rivian EVO families. PLL0 exposes even and odd outputs, while PLL1/3/4/6/8 expose even outputs and PLL2 is a Rivian EVO source without a post-divider object in this file.
- `struct parent_map` and `struct clk_parent_data` arrays declare mux inputs for source clocks. There are separate maps for board references, MCLK-style selections, block-specific PLL groups, and always-on parents.
- `struct freq_tbl` arrays capture supported rates for BPS, CAMNOC RT AXI, CCI, CPHY RX, CSI PHY timers, CSID, fast/slow AHB, ICP, IFE 0/1, IFE lite, IPE NPS, JPEG, MCLK0-7, SFE 0, sleep, and XO clocks.
- `struct clk_rcg2` objects implement the programmable source clocks. This file uses a mix of `clk_rcg2_shared_ops` and plain `clk_rcg2_ops`, which is a notable difference from the other files and suggests some sources do not use the shared command/update behavior.
- `struct clk_branch` objects expose the leaf clock gates for camera clients, including BPS, IFEs, IFE DSP clocks, IFE lite, IPE, JPEG, SFE, CAMNOC, CPAS, CSI timers, and MCLK outputs.
- `struct gdsc` models the power domains: Titan top, BPS, IFE 0, IFE 1, IPE 0, and SFE 0. Most child domains declare `cam_cc_titan_top_gdsc` as parent.
- `struct qcom_reset_map` defines reset offsets for BPS, ICP, IFE 0/1, IPE 0, and SFE 0.
- `cam_cc_x1e80100_clocks[]`, `cam_cc_x1e80100_gdscs[]`, `cam_cc_x1e80100_resets[]`, `cam_cc_x1e80100_plls[]`, and `cam_cc_x1e80100_critical_cbcrs[]` are the aggregate registration tables used by `cam_cc_x1e80100_desc`.

The file’s most important top-level API boundary is still `struct qcom_cc_desc`, which packages all of these objects for the shared probe helper.

## Control Flow
Operational flow follows the standard Qualcomm CAMCC pattern:

1. Static declarations define PLLs and their post-dividers.
2. Parent maps and frequency tables define legal mux and rate choices for each root clock.
3. `clk_rcg2` roots and `clk_branch` leaves assemble the visible clock tree for camera consumers.
4. GDSCs, resets, critical CBCRs, and registration arrays are collected into `cam_cc_x1e80100_driver_data` and `cam_cc_x1e80100_desc`.
5. The platform driver matches `"qcom,x1e80100-camcc"` and invokes `cam_cc_x1e80100_probe()`.
6. `cam_cc_x1e80100_probe()` calls `qcom_cc_probe(pdev, &cam_cc_x1e80100_desc)`, which performs actual registration with the Linux clock, reset, and power-domain frameworks.

Once registration is complete, there is very little custom control flow in this file. Runtime behavior is entirely callback-driven through CCF operations when downstream camera drivers request rates, enable gates, or manage associated domains.

## Dependencies
Direct dependencies include:

- Linux CCF, platform, module, and regmap headers.
- `dt-bindings/clock/qcom,x1e80100-camcc.h` for public resource IDs.
- Qualcomm helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.

Implicit dependencies include:

- Correct implementation of Lucid OLE and Rivian EVO PLL ops in the Qualcomm helper layer.
- The shared `qcom_cc_probe()` infrastructure for registration and RPM-aware handling, since `.use_rpm = true` is set in the descriptor.
- Correct behavior from consumer drivers that interpret the dt-binding IDs exported by this source.

## Integration Points
The main integration points are:

- Device tree binding through `"qcom,x1e80100-camcc"`.
- Clock, reset, and GDSC IDs from `qcom,x1e80100-camcc.h`, consumed by camera subsystem drivers.
- The RPM-aware Qualcomm clock framework path enabled by `.use_rpm = true`.
- Critical infrastructure clocks in `cam_cc_x1e80100_critical_cbcrs[]`, which preserve GDSC and sleep clock support during controller operation.
- Parent relationships to external references (`bi_tcxo`, `bi_tcxo_ao`, `sleep_clk`) and internal PLL outputs.

The camera clients integrate against stable IDs and generic kernel APIs, while this file absorbs the SoC-specific register layout and hierarchy differences for X1E80100.

## Risks
The risks are consistent with a large static hardware-description source:

- Register offsets and reset/GDSC addresses are hardcoded and not validated in-file, so hardware mismatches can survive compilation and only fail at runtime.
- The mixed use of `clk_rcg2_shared_ops` and `clk_rcg2_ops` increases the chance of subtle behavior differences between otherwise similar source clocks if the wrong ops table is assigned.
- The file reuses frequency tables across several similar clocks. That is efficient, but a mistaken shared table can introduce broad rate-programming regressions.
- Manual parent maps and parent-data arrays are easy to desynchronize from the intended hardware mux encoding.
- Child GDSCs depend on a correctly defined Titan top parent domain. A broken domain relationship can lead to sequencing bugs that look like clock failures.
- The exported array indices must remain aligned with the dt-binding header. Any numbering drift can redirect a consumer to the wrong clock or reset.

## Test/Build Signals
This source does not include dedicated tests. The relevant validation signals are:

- Successful kernel compilation against the Qualcomm clock helper infrastructure and `qcom,x1e80100-camcc.h`.
- Successful module registration via `module_platform_driver(cam_cc_x1e80100_driver)`.
- Successful probe through `qcom_cc_probe()` using the supplied regmap configuration, PLL list, clock tables, reset map, and GDSCs.
- Hardware integration signals from downstream camera drivers being able to acquire and use clocks, resets, and power domains without timeout or unsupported-rate failures.
- Stable low-power behavior around the critical GDSC and sleep CBCRs listed in `cam_cc_x1e80100_critical_cbcrs[]`.

Because the file is declarative, most regressions would appear as compile errors, probe failures, wrong clock rates, enable timeouts, or camera block bring-up failures rather than as isolated logic bugs inside the source itself.
