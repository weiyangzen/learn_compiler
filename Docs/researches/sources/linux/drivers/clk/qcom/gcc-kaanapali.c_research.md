# Research: sources/linux/drivers/clk/qcom/gcc-kaanapali.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the Kaanapali platform. It models the GCC register block as a large set of PLLs, root clock generators, muxes, dividers, branch clocks, reset lines, and GDSCs, then exposes them through the common Qualcomm clock-controller registration path. The scope is broad: PCIe, UFS, USB3, SDCC, QUPV3 serial blocks, camera, display, GPU, EVA, video, and interconnect-facing clocks all live in the same driver.

## Important APIs and Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define GPLL0, GPLL1, GPLL4, GPLL7, GPLL9, including the even post-divider for GPLL0.
- `struct clk_rcg2` is the main rate-programmable primitive. It is used for general-purpose clocks, PCIe auxiliary/rechange clocks, QUPV3 serial roots, SDCC application clocks, UFS roots, and USB roots. Multiple op tables appear, including `clk_rcg2_ops`, `clk_rcg2_shared_no_init_park_ops`, and `clk_rcg2_shared_floor_ops`, which signals different hardware programming semantics.
- `struct clk_regmap_phy_mux`, `struct clk_regmap_mux`, and `struct clk_regmap_div` wrap nonstandard sources such as pipe clocks and read-only post-dividers.
- `struct clk_branch` represents the leaf gates exported to consumers. Many branches carry `CLK_SET_RATE_PARENT`, so leaf rate requests propagate back into the source RCGs or PLL-derived parents.
- `struct gdsc` models six power domains: PCIe core/PHY, UFS memory PHY/UFS PHY, and USB3 core/PHY.
- `struct qcom_reset_map` defines the reset controller surface for camera, display, EVA, GPU, PCIe, QUP wrappers, PHYs, SDCC, UFS, USB3, and video.
- `struct clk_rcg_dfs_data gcc_dfs_clocks[]` marks a subset of QUPV3 roots as DFS-capable, letting the common driver wire dynamic frequency scaling hooks.
- `struct qcom_cc_driver_data` adds Kaanapali-specific registration metadata beyond the basic `qcom_cc_desc`: critical CBCRs, DFS RCGs, and a register-configuration callback.
- `struct qcom_cc_desc gcc_kaanapali_desc` is the top-level descriptor consumed by the common probe helper.

## Control Flow
The file is almost entirely declarative until probe time. First it declares parent ID enums and parent maps, then the PLLs and downstream mux/RCG/divider objects, then the branch clocks, GDSCs, reset map, DFS metadata, and descriptor tables.

Runtime entry is simple:
- `gcc_kaanapali_init()` registers the platform driver at `subsys_initcall` time.
- Device-tree matching is via `"qcom,kaanapali-gcc"`.
- `gcc_kaanapali_probe()` delegates to `qcom_cc_probe(pdev, &gcc_kaanapali_desc)`.
- During common registration, the descriptor supplies the regmap configuration, clock table, reset table, GDSC table, critical CBCR list, DFS roots, and `clk_kaanapali_regs_configure()`.
- `clk_kaanapali_regs_configure()` force-enables the UFS ICE memory core setting through `qcom_branch_set_force_mem_core()` for the UFS ICE core branch, which is the only explicit post-map hardware fixup in the file.

Clock topology generally follows a repeated pattern: PLL or external PHY source -> mux/RCG/divider -> branch gate -> consumer. Examples include PCIe pipe and aux clocks, UFS AXI/ICE/Unipro clocks, USB3 master/mock-UTMI/PHY-aux clocks, and many QUPV3 serial roots.

## Dependencies
- Linux clock framework headers and Qualcomm clock helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap*.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock IDs from `dt-bindings/clock/qcom,kaanapali-gcc.h`.
- External board-provided or PHY-provided parents identified by DT indices such as `bi_tcxo`, `sleep_clk`, `pcie_0_pipe_clk`, UFS symbol clocks, and the USB3 pipe clock.
- Qualcomm common clock-controller helpers such as `qcom_cc_probe()`, `qcom_branch_set_force_mem_core()`, and the common registration logic behind `qcom_cc_desc`.

## Integration Points
- Device tree integration is central. Consumers refer to the exported clock IDs from the Kaanapali DT binding, while the GCC node must also provide the external inputs enumerated near the top of the file.
- The driver is tightly coupled to PCIe, UFS, USB3, SDCC, and QUPV3 hardware blocks because it owns both their clock leaves and many of their resets and power domains.
- The DFS list is an integration point with the Qualcomm common clock code for runtime frequency scaling on QUPV3 serial roots.
- The `critical_cbcrs` list ensures a fixed set of always-on or boot-critical branch registers remain protected during registration, which affects system bring-up and low-level interconnect/boot paths.
- The GDSC table integrates this clock driver with power-domain control, not just clock gating.

## Risks
- The file is heavily offset-driven. Every clock, reset, and GDSC entry hardcodes register addresses and bit positions, so SoC revision mismatches or copy-paste mistakes can silently break unrelated subsystems.
- Several clocks use shared/no-init/floor op tables and external PHY-sourced muxes. Those are typically more fragile than plain RCGs because the common framework must preserve hardware state or cooperate with another block that owns part of the source path.
- Critical clocks and the explicit UFS memory-core force-on setting reduce power-management flexibility. If they are wrong, failures may be subtle: boot hangs, resume issues, or unexplained UFS/USB instability.
- This single file aggregates many unrelated domains. A change for one subsystem can accidentally perturb another because all registrations share one descriptor, one regmap, and one reset namespace.

## Test/Build Signals
- Build-time signals are the normal kernel driver ones: SPDX header, `MODULE_DESCRIPTION`, `MODULE_LICENSE`, a platform driver, and a DT match table for `"qcom,kaanapali-gcc"`.
- Registration happens through `subsys_initcall`, which indicates early availability is expected during platform bring-up.
- There is no self-test or validation logic in the file. The practical signals are structural: large exported clock table, reset table, GDSC table, DFS metadata, and the explicit critical-CBCR list.
- The presence of many `CLK_SET_RATE_PARENT` flags implies integration testing should exercise downstream consumers changing rates, not just simple enable/disable paths.
