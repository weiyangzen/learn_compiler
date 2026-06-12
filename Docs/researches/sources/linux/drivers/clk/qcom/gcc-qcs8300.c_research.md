# Research: sources/linux/drivers/clk/qcom/gcc-qcs8300.c

## Purpose

This file implements the Global Clock Controller (GCC) driver for the Qualcomm QCS8300 platform. Its job is to describe the SoC's GCC clock tree in kernel data structures, expose those clocks and resets through the common Qualcomm clock controller framework, and register a small set of power domains (GDSCs) that gate larger hardware blocks. The driver covers several subsystem families in one place: PCIe, UFS PHY, USB2/USB3, EMAC, SDCC, QUPV3 serial wrappers, GPU-facing clocks, display/video interconnect clocks, and a handful of reference or always-on gates.

At a high level, the file is declarative. Most of its size comes from static descriptions of PLLs, muxes, dividers, root clock generators, branch clocks, reset lines, and GDSCs. The imperative logic is concentrated in probe-time setup.

## Important APIs and Data Structures

### PLL and parent topology

- `struct clk_alpha_pll` is used for the root GPLLs (`gcc_gpll0`, `gcc_gpll1`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll9`). These PLLs all derive from the board TCXO input and use the Lucid Evo alpha PLL ops.
- `struct clk_alpha_pll_postdiv gcc_gpll0_out_even` exposes an even-divided output from `gcc_gpll0`.
- The `enum` blocks at the top separate device-tree parent indexes (`DT_*`) from internal parent selector IDs (`P_*`). That split is important because many downstream clocks choose among a mix of external inputs and internal PLL outputs.
- `struct parent_map` and `struct clk_parent_data` arrays define how mux selector values map onto concrete parent clocks. The file contains a large family of these tables because different peripheral clocks expose different parent choices.

### Programmable clock sources

- `struct clk_rcg2` is the main programmable source type for peripheral clocks such as EMAC PTP/RGMII, general-purpose clocks, PCIe auxiliary/rechange clocks, PDM, QUPV3 serial engines, SDCC1, UFS PHY internal clocks, and USB master/mock-UTMI/PHY auxiliary sources.
- `struct freq_tbl` tables constrain the legal rate plans for those RCGs. The repeated `F(...)` entries encode which parent is used and the M/N/D values needed for each supported frequency.
- `struct clk_regmap_mux` and `struct clk_regmap_phy_mux` are used when the source is fundamentally a selectable external/PHY signal rather than an internally synthesized rate. That is the case for PCIe pipe/aux clocks, UFS RX/TX symbol clocks, and the USB3 primary PHY pipe path.
- `struct clk_regmap_div` is used for simple post-source division on paths such as PCIe pipe dividers and mock UTMI post-dividers.

### Gate clocks, resets, and power domains

- `struct clk_branch` represents the individual on/off gates exported to consumers. The file contains the largest surface area here, because nearly every peripheral-facing clock ends as a branch gate backed by a halt register.
- `struct gdsc` is used for six power domains: EMAC0, PCIe 0, PCIe 1, UFS PHY, USB2 primary, and USB3 primary. Several of these use flags such as `VOTABLE`, `RETAIN_FF_ENABLE`, and `POLL_CFG_GDSCR`, which signals that power state transitions depend on hardware-specific retention and polling semantics.
- `struct qcom_reset_map gcc_qcs8300_resets[]` exposes the reset controls associated with those same subsystems, plus video reset/assert entries.
- `struct clk_regmap *gcc_qcs8300_clocks[]` is the master export table indexed by the `dt-bindings/clock/qcom,qcs8300-gcc.h` IDs. This table is the main integration contract between the driver and device-tree consumers.
- `struct qcom_cc_desc gcc_qcs8300_desc` bundles the clock table, reset map, GDSC array, and regmap config for framework registration.
- `struct clk_rcg_dfs_data gcc_dfs_clocks[]` marks the QUPV3 serial engine sources and the QUPV3 wrap3 serial source as DFS-managed dynamic frequency scaling clocks.

## Control Flow

### Static construction

The bulk of control flow is implicit in the static graph:

1. Root inputs are defined through `DT_*` indexes and internal GPLL objects.
2. Parent maps and parent-data arrays define valid upstream relationships.
3. RCGs, muxes, and dividers synthesize or select rates for subsystem-local source clocks.
4. Branch clocks gate those sources into named consumer-visible outputs.
5. The exported clock/reset/GDSC arrays connect those objects to framework-visible IDs.

That pattern repeats across the file, with each subsystem getting its own local source objects followed by gate objects that depend on them.

### Probe path

`gcc_qcs8300_probe()` is the only meaningful imperative routine:

1. It calls `qcom_cc_map()` to create a `regmap` for the GCC register block using `gcc_qcs8300_desc`.
2. It registers the DFS-capable RCGs with `qcom_cc_register_rcg_dfs()`.
3. It force-enables a small set of clocks via `qcom_branch_set_clk_en()` for camera, display, GPU configuration, and video AHB/XO paths. This is a policy decision baked directly into probe.
4. It calls `qcom_branch_set_force_mem_core()` for `gcc_ufs_phy_ice_core_clk`, indicating the UFS PHY ICE core path needs memory core retention semantics enabled before general registration.
5. It finishes by calling `qcom_cc_really_probe()` to publish all clocks, resets, and GDSCs to the common clock framework and power-domain framework.

Module lifecycle is conventional: `subsys_initcall(gcc_qcs8300_init)` registers the platform driver early in boot, and `module_exit(gcc_qcs8300_exit)` unregisters it on module removal.

## Dependencies

This driver depends directly on Linux common clock and Qualcomm clock-controller infrastructure:

- Core Linux interfaces: `clk-provider`, `platform_device`, `regmap`, `of`, and module support.
- Qualcomm clock helper headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap*.h`, `gdsc.h`, `reset.h`, and `common.h`.
- Device-tree clock ID contract: `dt-bindings/clock/qcom,qcs8300-gcc.h`.

The source file also depends on several external clock inputs supplied by the device tree or other clock providers:

- TCXO and sleep clock inputs.
- PCIe pipe and PHY auxiliary signals.
- UFS PHY RX/TX symbol clocks.
- USB3 PHY wrapper pipe clock.

Those inputs are not created here; this driver only references them through `DT_*` indexes and parent-data descriptors.

## Integration Points

The main integration points are:

- `of_device_id gcc_qcs8300_match_table[]` with compatible string `qcom,qcs8300-gcc`.
- The `gcc_qcs8300_clocks[]` export table, which is consumed by any downstream driver requesting GCC clocks by the IDs defined in the binding header.
- The `gcc_qcs8300_resets[]` table, which lets consumers assert/deassert block resets via reset-controller APIs.
- The `gcc_qcs8300_gdscs[]` array, which exposes power domains for EMAC, PCIe, UFS PHY, and USB blocks.
- The DFS registration of QUPV3 sources, which integrates these RCGs with Qualcomm's dynamic frequency scaling support.

Subsystem-wise, the file clearly acts as the central clock nexus for:

- PCIe 0 and PCIe 1, including aux, pipe, PHY auxiliary, rechange, AXI, and GDSC/reset control.
- UFS PHY, including AXI, ICE core, PHY auxiliary, UniPro, and RX/TX symbol paths.
- USB2/USB3 primary, including master, mock UTMI, sleep, PHY aux/com aux, pipe, and GDSCs.
- QUPV3 wrapper 0, 1, and 3 serial engines, including DFS-managed serial source clocks.
- EMAC0, SDCC1, PDM, GPU-facing clocks, and display/video/camera interconnect paths.

## Risks

- Probe-time always-on gates are hard-coded. If the required always-on set changes across board revisions or low-power modes, this file can silently waste power or fail to preserve necessary clocks.
- The driver is register-address heavy. A bad offset, halt bit, or reset register entry would compile cleanly but break runtime behavior in a way that is difficult to trace.
- Parent-map correctness is critical. Many RCGs and muxes select among several PLL and external parents; a mismatched selector value would produce the wrong source without obvious static warnings.
- DFS coverage is selective. Only the QUPV3 sources and one wrap3 source are registered for DFS; if another source later needs DFS participation, the omission would be easy to miss.
- `qcom_branch_set_force_mem_core()` is applied only to the UFS PHY ICE core clock. If similar retention semantics are required elsewhere, the driver currently encodes no general policy abstraction.
- The file mixes clocks for many unrelated subsystems. That centralization is normal for GCC drivers, but it raises maintenance risk because an edit for one block can accidentally affect shared parents or arrays used by another.

## Test and Build Signals

- The file is written as a standard kernel platform driver with `MODULE_DEVICE_TABLE`, `subsys_initcall`, and `MODULE_LICENSE`, which is a strong signal that it is intended to be compiled into the Linux clock driver set rather than used standalone.
- There are no unit tests, self-tests, debug hooks, or assertions in the file. Validation is expected to happen through kernel build coverage, successful probe on matching hardware, and downstream peripheral functionality.
- Build success depends on the dt-binding ID header matching the exported `gcc_qcs8300_clocks[]` indexes. If the binding enum changes without updating this file, compile-time or runtime mismatches are likely.
- Successful runtime bring-up requires the compatible string `qcom,qcs8300-gcc`, a valid register region that matches the declared `regmap_config`, and the external parent clocks referenced by the `DT_*` indices.
- The explicit error handling in probe is narrow but clear: mapping failure or DFS registration failure aborts registration immediately, while later registration is delegated to `qcom_cc_really_probe()`.
