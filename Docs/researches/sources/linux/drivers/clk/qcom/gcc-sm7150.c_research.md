# Research: sources/linux/drivers/clk/qcom/gcc-sm7150.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SM7150 SoC. It declares the GCC-managed PLLs, root generators, branch gates, resets, and GDSCs for major subsystems such as PCIe, UFS, USB, QUPV3, storage, display, camera, GPU, NPU, voltage-scaling support, and video, then registers them with the Qualcomm common clock-controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define GPLL0, GPLL6, GPLL7, and the exported GPLL0 even output.
- `struct clk_fixed_factor gcc_pll0_main_div_cdiv` is a notable difference from the other two files: it exports a non-regmap hardware clock derived from GPLL0 by a fixed divide-by-2 relationship.
- `struct parent_map`, `struct clk_parent_data`, `struct freq_tbl`, and `struct clk_rcg2` define the programmable source clocks for CPU AHB/RBCPR, PCIe aux/refgen, QUPV3 serial engines, SDCC1/2/4, TSIF, UFS PHY, USB, VS control, and sensor-related clocks.
- `struct clk_branch` models the numerous gate clocks for PCIe, camera, display, GPU, NPU, QUPV3, storage, TSIF, UFS, USB, voltage scaling, and video.
- `struct gdsc` covers PCIe, UFS PHY, USB30, and several IOMMU vote domains across aggre NOC and MMNOC.
- `gcc_sm7150_hws[]` is a dedicated export table for the fixed-factor `clk_hw`, while `gcc_sm7150_clocks[]` carries the regmap-backed clocks. Both are referenced by `struct qcom_cc_desc gcc_sm7150_desc`.
- `gcc_sm7150_resets[]` and `gcc_sm7150_dfs_desc[]` provide reset mappings and DFS registrations, respectively.

## Control Flow
The file builds the static clock-controller description first and uses `gcc_sm7150_probe()` for the active setup sequence.

At probe time, `qcom_cc_map()` maps the controller registers. The driver then writes three MISC registers with `regmap_update_bits()` to disable the GPLL0 active input to MM blocks, NPU, and GPU, steering those domains away from the direct active-input path. It also forces several clocks on with `qcom_branch_set_clk_en()`: CPUSS GNOC, video AHB/XO, camera AHB/XO, display AHB/XO, and GPU config AHB. Those always-on enables are a platform policy embedded directly in the driver.

After the routing and always-on setup, the driver registers DFS support for all QUPV3 serial-engine source clocks across both wrappers through `qcom_cc_register_rcg_dfs()`. If that succeeds, it invokes `qcom_cc_really_probe()` to register the descriptor contents, including both the regmap-backed clock array and the standalone fixed-factor `clk_hw` array.

The platform driver is registered at `subsys_initcall()` time, binds `"qcom,sm7150-gcc"`, and unregisters on module exit.

## Dependencies
- Linux kernel infrastructure from `<linux/clk-provider.h>`, `<linux/err.h>`, `<linux/kernel.h>`, `<linux/mod_devicetable.h>`, `<linux/platform_device.h>`, and `<linux/regmap.h>`.
- Qualcomm local clock headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree IDs from `<dt-bindings/clock/qcom,sm7150-gcc.h>`.
- Qualcomm common clock-controller helpers for mapping, forced branch enable, DFS registration, and final descriptor registration.

## Integration Points
- Device-tree matching is through `"qcom,sm7150-gcc"`.
- Clock clients integrate through both `gcc_sm7150_clocks[]` and `gcc_sm7150_hws[]`; the latter is required because `gcc_pll0_main_div_cdiv` is exported as a plain `clk_hw` rather than a `clk_regmap`.
- Reset consumers use `gcc_sm7150_resets[]`, which includes PCIe and PHY resets, UFS PHY reset, USB resets, QUSB2 PHY reset, and a bitfield-style video AXI reset with an explicit delay.
- Power-domain consumers use `gcc_sm7150_gdscs[]` for PCIe, UFS PHY, USB30, and multiple IOMMU vote domains.
- Peripheral and subsystem drivers for PCIe, TSIF, SDCC4, and voltage-scaling related clocks depend on this file in ways that do not appear in the SM6350 or SM6375 variants, making SM7150 the broadest peripheral mix of the three.

## Risks
- The split export model between `clk_hws` and `clks` adds an extra integration surface; forgetting to place a non-regmap clock into `gcc_sm7150_hws[]` would make it invisible even if its object exists locally.
- Hard-coded always-on enables and MISC register writes assume stable hardware semantics across the `"qcom,sm7150-gcc"` compatible population.
- The DFS table spans sixteen QUPV3 serial-engine roots, so wrapper or index mismatches would affect a large number of UART/I2C/SPI-capable peripherals.
- `GCC_VIDEO_AXI_CLK_BCR` uses a nontrivial reset description with `.bit` and `.udelay`; regressions in that entry would be easy to miss because it differs from the simple register-only reset mappings around it.
- As with the other files, the large number of hand-maintained register offsets and halt policies makes structural review critical after any edit.

## Test/Build Signals
- Build signals include successful compilation of the mixed `clk_hw` and `clk_regmap` descriptor layout and correct linkage against the SM7150 dt-binding constants.
- Runtime success is indicated by `gcc_sm7150_probe()` completing register mapping, MISC routing changes, always-on clock enables, DFS registration, and `qcom_cc_really_probe()` without error.
- Functional validation should include bring-up signals from PCIe, QUPV3 wrapper instances 0 and 1, SDCC4, TSIF, UFS, USB3, and display/camera/video consumers, since those blocks depend on the file’s unique clocks, resets, or power domains.
