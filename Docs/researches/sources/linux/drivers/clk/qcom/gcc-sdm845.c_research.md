# Research: sources/linux/drivers/clk/qcom/gcc-sdm845.c

## Purpose

This file implements the GCC driver for SDM845-class hardware and also carries the closely related SDM670 variant. It defines the top-level PLLs, programmable source clocks, branch gates, resets, and GDSCs needed to bring up major subsystems such as QUPv3, PCIe, UFS, USB3, display, camera, video, GPU, and voltage-sensor control.

## Important APIs and Data Structures

- `struct clk_alpha_pll` instances `gpll0`, `gpll4`, and `gpll6` use the FABIA PLL type, with `gpll0_out_even` exposed as a post-divider via `struct clk_alpha_pll_postdiv`.
- Shared `parent_map` and `clk_parent_data` tables encode clock mux options including `bi_tcxo`, sleep clock, audio reference clock, GPLL outputs, and always-on parent variants such as `bi_tcxo_ao`.
- Many `struct freq_tbl` plus `struct clk_rcg2` objects define programmable roots for CPU support clocks, GP clocks, PCIe auxiliary/reference clocks, QSPI, QUPv3 serial engines, SDCC, TSIF, UFS card/UFS PHY, USB3 primary/secondary, and VS control.
- `struct clk_branch` objects gate the final leaf clocks. The file contains a very large export surface, split between `gcc_sdm670_clocks[]` and `gcc_sdm845_clocks[]`.
- `struct gdsc` objects represent major power domains such as PCIe, UFS card, UFS PHY, USB3 primary/secondary, and multiple HLOS vote MMU/TBU domains. Several use `POLL_CFG_GDSCR`, showing that power-state polling semantics matter.
- `struct qcom_reset_map gcc_sdm845_resets[]` centralizes reset register offsets for both variants.
- Two descriptors, `gcc_sdm670_desc` and `gcc_sdm845_desc`, share the same regmap configuration but export different clock and GDSC tables.
- Dynamic frequency scaling registration is encoded through `gcc_dfs_clocks[]` and `DEFINE_RCG_DFS(...)`, then activated with `qcom_cc_register_rcg_dfs()`.

## Control Flow

The file registers its platform driver at `core_initcall(gcc_sdm845_init)`. Probe proceeds in a few distinct steps:

1. `gcc_sdm845_probe()` calls `qcom_cc_map()` to create a regmap view of the GCC registers.
2. It clears the active GPLL0 feed into MMSS and GPU through direct writes to MISC registers `0x09ffc` and `0x71028`, a platform-specific initialization step outside the generic framework.
3. It registers DFS support for all QUPv3 serial-engine root clocks by calling `qcom_cc_register_rcg_dfs()`.
4. It selects either `gcc_sdm670_desc` or `gcc_sdm845_desc` from `of_device_get_match_data()`.
5. `qcom_cc_really_probe()` publishes the clocks, resets, and GDSCs for the matched variant.

The declarative tables dominate the file; runtime logic is intentionally short and relies on the shared Qualcomm helper layer.

## Dependencies

- Linux common clock framework and Qualcomm helper modules: `common.h`, `clk-regmap.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `clk-alpha-pll.h`, `gdsc.h`, and `reset.h`.
- Regmap and reset-controller infrastructure.
- DT binding constants from `dt-bindings/clock/qcom,gcc-sdm845.h`.
- Optional build-time integration with `CONFIG_SDM_LPASSCC_845`, which conditionally adds LPASS-related clocks.
- Module soft dependency on `rpmhpd`, signaling an external power-domain dependency during system bring-up.

## Integration Points

- DT matching distinguishes `qcom,gcc-sdm670` from `qcom,gcc-sdm845`, with the match data deciding which exported clock inventory is valid.
- Peripheral drivers depend on the binding IDs backed by `gcc_sdm670_clocks[]` or `gcc_sdm845_clocks[]` for access to QUPv3, PCIe, UFS, USB, display, camera, video, GPU, and sensor clocks.
- GDSCs expose power-domain control used by PCIe, UFS, USB, and MMU/TBU clients.
- DFS registration for QUPv3 serial engines is an integration point with runtime frequency scaling logic outside this file.
- The conditional LPASS clocks mean other subsystems can gain or lose GCC clock registrations depending on kernel configuration.

## Risks

- Variant handling is compact but subtle: probe always maps with the SDM845 descriptor, then switches to the matched descriptor only for final registration. That assumes the underlying register space and mapping limits are safe for both variants.
- The direct MISC register writes that disable GPLL0 active inputs are board-critical behavior; changing them incorrectly can destabilize display or GPU clocking.
- DFS registration adds another failure point before `qcom_cc_really_probe()`. A DFS setup bug can block the entire controller from registering.
- Shared reset tables and mostly shared infrastructure between SDM670 and SDM845 simplify maintenance, but they also raise the risk of cross-variant drift if one SoC diverges.
- The file is large and table-heavy, so mux-parent mistakes, rate-table mistakes, or missing branch exports are easy to introduce without obvious compile-time failures.

## Test and Build Signals

- Build signals include successful compilation with the Qualcomm clock framework, DT binding header, and any optional `CONFIG_SDM_LPASSCC_845` paths.
- Runtime success is indicated by driver binding through `core_initcall`, successful DFS registration, and `qcom_cc_really_probe()` completing for the matched variant.
- There are no dedicated unit tests in the file. Effective validation is platform boot plus exercising QUPv3 serial engines, PCIe, UFS, USB3, display, camera, video, and GPU paths.
- The module metadata (`MODULE_ALIAS`, `MODULE_SOFTDEP`, `MODULE_DESCRIPTION`) gives additional build and load expectations, especially the ordering hint that `rpmhpd` should be available first.
