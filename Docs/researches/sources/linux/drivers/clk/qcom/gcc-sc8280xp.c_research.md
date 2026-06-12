# Research: sources/linux/drivers/clk/qcom/gcc-sc8280xp.c

## Purpose

This file is the Qualcomm Global Clock Controller driver for the SC8280XP platform. It models the SoC-wide GCC clock tree, reset lines, and power domains, then registers them with the common Qualcomm clock controller framework so device tree consumers can request clocks, reset controls, and GDSCs by the IDs defined in `dt-bindings/clock/qcom,gcc-sc8280xp.h`. The file is largely declarative: most of its size comes from static descriptions of PLLs, RCGs, muxes, dividers, branches, resets, and GDSCs rather than imperative logic.

## Important APIs And Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the root GPLLs and the `gcc_gpll0_out_even` post-divider (`gcc_gpll0` starts at line 112). These are the top-level sources that feed many downstream clocks.
- `enum` blocks near lines 30 and 66 define DT input indices and internal parent IDs. The comment above the first enum states that order must match the DT binding, so these enums are part of the ABI between the driver and device tree.
- `struct parent_map` plus `struct clk_parent_data` arrays encode how hardware mux selector values map to logical parents. These are reused across many RCG and mux definitions.
- `struct clk_rcg2` instances define programmable rate generators for subsystems such as EMAC, QUPv3, PCIe, UFS, SDCC, USB3, and USB4. Example: `gcc_emac0_ptp_clk_src` at line 1098.
- `struct clk_regmap_mux`, `struct clk_regmap_phy_mux`, and `struct clk_regmap_div` describe pure mux/divider stages, especially for PHY pipe clocks and QUP/PCIe/USB post-dividers. Example: `gcc_pcie_2a_pipe_div_clk_src` at line 2357.
- `struct clk_branch` describes gateable leaf clocks and bus/interface clocks. These dominate the middle of the file and attach consumer-visible names to upstream sources. Example: `gcc_qupv3_wrap0_s0_clk` at line 4672.
- `struct gdsc` entries beginning at line 6755 model power domains for PCIe, UFS, USB3, USB4, EMAC, and MMU/TBU voters.
- `static struct clk_regmap *gcc_sc8280xp_clocks[]` at line 6985 is the main export table indexed by DT binding clock IDs; `gcc_sc8280xp_resets[]` at line 7368 does the same for reset IDs; `gcc_sc8280xp_gdscs[]` does it for power domains.
- `static const struct clk_rcg_dfs_data gcc_dfs_clocks[]` at line 7477 registers dynamic frequency scaling support specifically for the QUPv3 serial engine RCGs.
- `static const struct qcom_cc_desc gcc_sc8280xp_desc` aggregates regmap config, clocks, resets, and GDSCs for the common registration helpers.

## Control Flow

Most behavior is data-driven until probe time.

1. Static initialization builds the clock graph:
   - DT input clocks are identified by the first enum.
   - Parent selector IDs are identified by the second enum.
   - PLLs, parent maps, RCGs, muxes, dividers, branches, resets, and GDSCs are declared in dependency order so later objects can point at earlier `clk_hw` instances.
2. `gcc_sc8280xp_probe()` (line 7522) performs runtime setup:
   - Enables runtime PM via `devm_pm_runtime_enable()`.
   - Powers the controller block with `pm_runtime_resume_and_get()`.
   - Maps the controller registers using `qcom_cc_map()`.
   - Forces a small set of AHB/XO clocks on with `qcom_branch_set_clk_en()` for camera, display, GPU, and video blocks. This is an explicit policy choice to keep critical infrastructure clocks alive.
   - Registers DFS-managed RCGs through `qcom_cc_register_rcg_dfs()`.
   - Calls `qcom_cc_really_probe()` to register all clocks, resets, and GDSCs with the common clock framework and genpd plumbing.
   - Drops the runtime PM reference on success, or uses `pm_runtime_put_sync()` on failure.
3. Platform-driver hookup is conventional:
   - The OF match table binds `"qcom,gcc-sc8280xp"` (line 7570).
   - `subsys_initcall()` registers the platform driver early in boot.

There is no custom runtime clock algorithm in this file beyond the common framework operations selected in each `clk_init_data`. Operational behavior is mostly delegated to helpers such as `clk_rcg2_shared_ops`, `clk_branch2_ops`, `clk_regmap_mux_closest_ops`, `clk_regmap_div_ro_ops`, and Qualcomm clock-controller registration helpers.

## Dependencies

- Linux common clock framework headers and types: `linux/clk-provider.h`, `clk_hw`, `clk_init_data`, rate/gate APIs.
- Qualcomm clock controller internals from sibling source files:
  - `clk-alpha-pll.h`
  - `clk-branch.h`
  - `clk-rcg.h`
  - `clk-regmap.h`
  - `clk-regmap-divider.h`
  - `clk-regmap-mux.h`
  - `clk-regmap-phy-mux.h`
  - `common.h`
  - `gdsc.h`
  - `reset.h`
- Device tree ABI from `dt-bindings/clock/qcom,gcc-sc8280xp.h`.
- Runtime PM, platform bus, OF matching, and regmap infrastructure.

The file depends heavily on common Qualcomm helper semantics. For example, the meaning of `BRANCH_HALT_VOTED`, `VOTABLE`, `RETAIN_FF_ENABLE`, DFS registration, and RCG programming comes from shared code rather than local implementation.

## Integration Points

- Device tree consumers use the exported clock IDs from the `gcc_sc8280xp_clocks[]` table to acquire clocks by phandle.
- Reset consumers use IDs exported through `gcc_sc8280xp_resets[]`.
- Power-domain consumers use GDSCs exported through `gcc_sc8280xp_gdscs[]`.
- PHY and controller subsystems integrate through dedicated parent inputs and muxes:
  - PCIe pipe clocks are sourced from PHY mux/divider blocks.
  - UFS symbol clocks can select PHY/card symbol inputs or fallback to `bi_tcxo`.
  - USB4/USB3 interoperate through several pipe GMUX and SYS/PCIe mux stages.
- QUPv3 serial engines integrate with DFS through `gcc_dfs_clocks[]`, implying runtime frequency changes coordinated by the Qualcomm DFS support path.
- The always-on `qcom_branch_set_clk_en()` writes in probe are integration-critical because they preserve base clocks expected by camera/display/GPU/video subsystems outside normal per-consumer enable sequencing.

## Risks

- DT ABI fragility: the first enum explicitly must match binding order. Reordering or inserting values incorrectly would silently break clock lookup for downstream DT users.
- Large declarative surface: the driver contains hundreds of static entries. Copy/paste mistakes in offsets, parent maps, halt registers, or enable bits are easy to introduce and hard to spot by inspection.
- Shared-parent complexity: many leaf branches point through multiple mux and divider layers. A wrong parent assignment can produce a valid-looking but electrically incorrect clock path.
- Always-on policy risk: the probe path force-enables several clocks unconditionally. If future hardware revisions or low-power expectations differ, this may cause unnecessary power draw or mask dependency bugs elsewhere.
- Reset/power coupling risk: many resets and GDSCs are named similarly to clock branches. If IDs in the tables drift from `dt-bindings`, consumers may target the wrong hardware block.
- Read-only divider assumptions: PCIe and some USB/QUP dividers use `clk_regmap_div_ro_ops`, so software assumes the hardware-programmed divider is authoritative. If firmware or bootloader programming changes unexpectedly, Linux inherits that state.
- Probe failure handling is simple but all-or-nothing. Failures in regmap mapping, DFS registration, or common probe abort the entire GCC registration, which would have wide platform impact.

## Test/Build Signals

- Structural build signals in the file:
  - `gcc_sc8280xp_desc` ties together regmap config, clock table, reset map, and GDSCs, which is the standard Qualcomm CC registration pattern and suggests the file is intended to compile cleanly within the existing framework.
  - The `clk_regmap *` table exports both source clocks and leaf clocks, which matches how other Qualcomm GCC drivers expose programmable and consumer-visible nodes.
  - DFS registration is limited to QUPv3 serial-engine sources, which is consistent with clocks that need runtime rate switching.
- Runtime signals implied by the implementation:
  - Successful probe requires runtime PM resume, register mapping, DFS registration, and `qcom_cc_really_probe()`.
  - Critical camera/display/GPU/video clocks are expected to be enabled immediately after probe.
  - Consumers of PCIe, UFS, USB3, USB4, EMAC, SDCC, and QUPv3 clocks depend on correct table indexing and parent wiring.
- No project-wide build or runtime test was executed as part of this research task, so there is no direct validation signal beyond the file’s internal structure and conventional Qualcomm GCC driver pattern.
