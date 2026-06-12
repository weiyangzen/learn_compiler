# Research: sources/linux/drivers/clk/qcom/gcc-glymur.c

## Purpose

This file implements the Qualcomm Global Clock Controller driver for the Glymur SoC. It describes the clock tree, reset lines, and power domains that the common Qualcomm clock controller framework exposes to the rest of the kernel when a device tree node with compatible string `qcom,glymur-gcc` is probed.

The file is primarily declarative: it encodes register offsets, parent relationships, rate tables, branch gates, reset mappings, and GDSC power-domain metadata for major subsystems including PCIe, USB2/USB3/USB4, UFS PHY, QUPv3 serial blocks, SDCC, camera, display, GPU, AV1/EVA, and video.

## Important APIs And Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define root GPLL sources such as `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll14`, and their even post-dividers. These establish fixed-rate roots used by downstream muxes and RCGs.
- `struct parent_map` plus `struct clk_parent_data` arrays describe how logical parents map to hardware mux selector values. The many `gcc_parent_map_*` and `gcc_parent_data_*` tables are reused across families of clock sources.
- `struct clk_rcg2` instances model rate-configurable generator clocks. Representative examples include `gcc_gp1_clk_src`, `gcc_pcie_*_aux_clk_src`, `gcc_qupv3_*_clk_src`, `gcc_sdcc*_apps_clk_src`, `gcc_ufs_phy_*_clk_src`, and `gcc_usb*_master_clk_src`. Frequency choices come from `struct freq_tbl` arrays and typically use `clk_rcg2_shared_no_init_park_ops`.
- `struct clk_regmap_mux` and `struct clk_regmap_phy_mux` instances define mux-only sources for pipe, PHY, and symbol clocks, especially around PCIe, UFS PHY, USB3, and USB4 datapaths.
- `struct clk_regmap_div` instances add post-dividers for selected paths such as PCIe div2 pipe clocks, QUPv3 outputs, and USB mock UTMI clocks.
- `struct clk_branch` instances implement on/off gate clocks with halt checking, optional hardware clock gating bits, and optional parent linkage. These are the bulk of the file and correspond to the clock IDs exported through the binding header `dt-bindings/clock/qcom,glymur-gcc.h`.
- `struct gdsc` entries in `gcc_glymur_gdscs[]` define power domains for PCIe tunnels/PHYs, UFS PHY, USB controllers, and USB PHY blocks.
- `struct qcom_reset_map gcc_glymur_resets[]` maps reset IDs to block reset registers and, for some entries, bit positions.
- `struct clk_regmap *gcc_glymur_clocks[]` is the master index table that binds device-tree clock IDs to the concrete clock objects defined earlier in the file.
- `struct qcom_cc_driver_data` and `struct qcom_cc_desc` package all of the above for `qcom_cc_probe()`.

## Control Flow

The runtime control flow is short and framework-driven.

1. Module initialization registers `gcc_glymur_driver` through `subsys_initcall(gcc_glymur_init)`.
2. Device-tree matching selects this driver for `qcom,glymur-gcc`.
3. `gcc_glymur_probe()` delegates immediately to `qcom_cc_probe(pdev, &gcc_glymur_desc)`.
4. The common Qualcomm clock framework consumes `gcc_glymur_desc`, creates the regmap using `gcc_glymur_regmap_config`, registers clocks/resets/GDSCs, and exposes them to the kernel clock, reset, and genpd frameworks.
5. During setup, `clk_glymur_regs_configure()` forces memory core retention for `gcc_ufs_phy_ice_core_clk` by calling `qcom_branch_set_force_mem_core()`.
6. The framework also treats the `gcc_glymur_critical_cbcrs[]` registers as critical clock branches that must remain enabled and registers DFS-capable QUPv3 RCGs from `gcc_dfs_clocks[]`.

Within the declarative clock tree, the common pattern is PLL root -> mux/RCG/divider -> branch gate -> consumer subsystem. PCIe and USB/USB4 paths add several PHY-facing mux layers that select external pipe clocks sourced from device-tree parents.

## Dependencies

- Linux common clock framework headers such as `linux/clk-provider.h`.
- Qualcomm internal clock controller helpers from local headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree binding constants from `dt-bindings/clock/qcom,glymur-gcc.h`. The array indexes in `gcc_glymur_clocks[]`, `gcc_glymur_gdscs[]`, and `gcc_glymur_resets[]` depend on those IDs staying synchronized with the binding header.
- External parent clocks provided by the GCC device-tree node, including `bi_tcxo`, `sleep_clk`, multiple PCIe pipe clocks, USB3/USB4 PHY clocks, and UFS symbol clocks, referenced through the `DT_*` enumerators.
- The Qualcomm common clock probe path `qcom_cc_probe()` and helpers such as `qcom_branch_set_force_mem_core()`.

## Integration Points

- Device tree integration:
  - Matches `compatible = "qcom,glymur-gcc"`.
  - Imports a large set of parent clocks from the DT node by index via the first `enum` block.
  - Exports clock IDs defined by `qcom,glymur-gcc.h` to consumers across the SoC.
- Reset controller integration:
  - `gcc_glymur_resets[]` exposes block resets for PCIe, USB, PHY, QUPv3, SDCC, video, GPU, and other IP.
- Power-domain integration:
  - `gcc_glymur_gdscs[]` registers GDSC domains so consumers can coordinate power sequencing with clock control.
- Dynamic frequency scaling integration:
  - `gcc_dfs_clocks[]` identifies QUPv3 RCGs that can participate in DFS handling through Qualcomm clock framework support.
- Critical clock handling:
  - `gcc_glymur_critical_cbcrs[]` marks a small set of camera/display/GPU/video clocks as always-on or framework-protected to avoid fatal subsystem clock loss.

## Risks

- Binding drift risk: the file depends on exact alignment between the clock/reset/GDSC arrays and the IDs in `qcom,glymur-gcc.h`. A mismatch would silently register the wrong object for a public ID.
- Register programming risk: this file is almost entirely raw register offsets, selector values, and bit masks. Copy/paste mistakes are plausible, especially across the repeated PCIe and USB4 blocks.
- Parent topology risk: mux parents are encoded through separate `parent_map` and `clk_parent_data` tables. If the selector value map does not match the parent ordering, rate changes can select the wrong upstream source.
- External clock dependency risk: several PHY and pipe muxes rely on DT-supplied external clocks. Missing or misordered DT parents would break bring-up even though the GCC driver itself still probes.
- Critical clock risk: the list of critical CBCRs is small and manually curated. Omitting a truly required fabric or interface clock can lead to hard-to-diagnose boot or runtime hangs.
- Power/clock coordination risk: GDSC definitions for PCIe/USB/UFS domains must match the corresponding branch clocks and resets. Inconsistent offsets or flags could cause sequencing failures or stuck halt checks.
- UFS special-case risk: `clk_glymur_regs_configure()` applies a force-memory-core setting specifically for the UFS PHY ICE core clock, implying hardware-specific retention behavior that can regress if renamed or refactored incorrectly.

## Test And Build Signals

- Build signal:
  - The file is a standard kernel platform driver with normal module metadata and should compile when the corresponding Qualcomm clock driver configuration is enabled.
  - The presence of `MODULE_DEVICE_TABLE`, `subsys_initcall`, `module_exit`, and the `qcom_cc_probe()` descriptor path indicates no custom build-time generation logic in this file.
- Structural validation signals inside the file:
  - `ARRAY_SIZE(...)` is used consistently for parent, clock, GDSC, reset, DFS, and critical-clock tables, reducing manual count errors.
  - Most clocks use established Qualcomm helper ops such as `clk_branch2_ops`, `clk_rcg2_shared_no_init_park_ops`, and PLL/postdiv ops rather than bespoke logic.
- Runtime validation signals implied by the design:
  - Successful probe depends on the regmap spanning up to `0x1f8ff0`.
  - Clock consumers for PCIe, UFS, USB, QUPv3, and SDCC provide indirect bring-up coverage because they require correct parent selection, rate programming, branch gating, and reset registration.
  - Halt-check-enabled branches and GDSC polling provide some runtime detection of misprogrammed enable/disable sequences, though failures would generally show up only on target hardware.
