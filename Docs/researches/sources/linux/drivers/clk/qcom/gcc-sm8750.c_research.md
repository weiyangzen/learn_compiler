# Research: sources/linux/drivers/clk/qcom/gcc-sm8750.c

## Purpose

This file implements the Qualcomm Global Clock Controller (GCC) driver for the SM8750 SoC. It describes the clock tree, reset lines, and power domains exposed by the GCC hardware block, then registers that description with the Qualcomm common clock framework so device tree consumers can request clocks, resets, and GDSCs by the IDs defined in `qcom,sm8750-gcc.h` (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:12`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:3192`).

## Important APIs/Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the root GPLL sources such as `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll9`, plus the even post-divider derived from `gcc_gpll0` (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:53`).
- Parent-selection metadata is split between `parent_map` arrays and matching `clk_parent_data` arrays. The `DT_*` enum indexes incoming device-tree clocks, while the `P_*` enum assigns symbolic parent IDs used by frequency tables and muxes (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:26`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:37`).
- `struct clk_regmap_mux` and `struct clk_regmap_phy_mux` describe input selection for PHY-facing clocks such as PCIe pipe, UFS RX/TX symbol, and USB3 pipe sources (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:304`).
- `struct clk_rcg2` plus `struct freq_tbl` arrays define programmable root clock generators for peripheral source clocks. Examples include general-purpose clocks, PCIe auxiliary/rechange clocks, QUPV3 serial engine clocks, SDCC clocks, UFS clocks, and USB master/UTMI clocks (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:378`).
- `struct clk_regmap_div` is used for read-only post-dividers whose parent is another defined source clock, such as `gcc_qupv3_wrap1_s2_clk_src` and `gcc_usb30_prim_mock_utmi_postdiv_clk_src` (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:1046`).
- `struct clk_branch` entries represent leaf gate clocks with halt-check policy and optional HWCG metadata. The file contains a large flat catalog of branch clocks that reference the PLL/RCG/mux sources as parents and form the bulk of exported clock IDs.
- `struct gdsc` instances model power domains for PCIe, UFS, and USB blocks, and `struct qcom_reset_map` enumerates the reset registers/bit positions exported by this GCC block (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3118`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:3127`).
- `struct qcom_cc_desc gcc_sm8750_desc` is the central descriptor passed to the Qualcomm clock framework. It bundles the regmap config, the full clock lookup table, resets, and GDSCs (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3184`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:3192`).

## Control Flow

The file is almost entirely declarative until probe time. Static initialization builds the clock graph from roots to leaves: PLLs, parent maps, muxes, RCGs, dividers, branch clocks, the global `gcc_sm8750_clocks[]` ID table, GDSCs, and resets.

At runtime, `gcc_sm8750_probe()` is the only active setup path (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3208`):

1. `qcom_cc_map()` maps the hardware registers using `gcc_sm8750_desc` and returns a regmap (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3213`).
2. `qcom_cc_register_rcg_dfs()` registers dynamic frequency scaling support for a selected subset of QUPV3 RCGs listed in `gcc_dfs_clocks[]` (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3165`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:3217`).
3. The probe function force-enables a small set of always-on support clocks by directly setting branch enable bits via `qcom_branch_set_clk_en()` and two explicit `regmap_update_bits()` calls for PCIe RSCC-related bits (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3222`).
4. It forces memory-core retention for the UFS PHY ICE core and UFS PHY AXI clocks via `qcom_branch_set_force_mem_core()` before final registration (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3248`).
5. `qcom_cc_really_probe()` publishes the descriptor to the common clock framework, making the clocks, resets, and GDSCs available to consumers (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3252`).

Module initialization is standard Linux platform-driver flow: `subsys_initcall(gcc_sm8750_init)` registers the driver early enough for core platform clock consumers, and `module_exit()` unregisters it on module removal (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3255`).

## Dependencies

- Linux kernel infrastructure: `platform_driver`, module lifecycle helpers, device-tree matching, and regmap (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:6`).
- Qualcomm clock framework internals from local headers such as `common.h`, `clk-rcg.h`, `clk-branch.h`, `clk-alpha-pll.h`, `gdsc.h`, and `reset.h`. These provide the clock ops tables, descriptor glue, branch helpers, and power-domain/reset abstractions this file instantiates (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:14`).
- Device-tree clock IDs from `dt-bindings/clock/qcom,sm8750-gcc.h`, which must stay numerically aligned with the `gcc_sm8750_clocks[]`, GDSC, and reset tables (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:12`).
- External input clocks supplied through DT indexes, including `bi_tcxo`, `sleep_clk`, PCIe pipe clock, UFS PHY symbol clocks, and USB3 PHY wrapper pipe clock (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:26`).

## Integration Points

- Device tree binds the driver through `compatible = "qcom,sm8750-gcc"` in `gcc_sm8750_match_table[]` (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3202`).
- Downstream device drivers consume exported clock IDs through the large `gcc_sm8750_clocks[]` table, which maps each enum constant from the dt-binding header to a `clk_regmap` object (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3110`).
- Reset consumers integrate through `gcc_sm8750_resets[]`, which exposes block control registers and async reset bits for camera, display, EVA, GPU, PCIe, QUPV3, SDCC, UFS, USB, and video subsystems (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3127`).
- Power-domain consumers integrate through the exported GDSCs for PCIe, UFS, and USB (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3118`).
- DFS integration is selective rather than global: only the listed QUPV3 RCG sources are registered for dynamic frequency scaling, which matters for serial-engine clients expecting DFS-aware behavior (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3165`).

## Risks

- The driver is table-heavy and index-sensitive. A mismatch between the dt-binding enums and the `gcc_sm8750_clocks[]`/reset/GDSC arrays would silently hand consumers the wrong resource (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3192`).
- Parent-map and parent-data tables must remain aligned. If a mux or RCG references a `parent_map` entry that no longer matches the corresponding `clk_parent_data` array, rate selection can target the wrong source or fail unexpectedly (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:149`).
- Several clocks use hand-authored fractional frequency tables, including QUPV3 serial and USB master sources. Incorrect `F(...)` entries would not be caught here and could produce marginal peripheral timing (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:596`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:990`).
- Probe contains hard-coded always-on register writes and force-mem-core overrides. Those are board/SoC-behavior assumptions embedded outside the declarative tables, so future hardware revisions or low-power policy changes may require manual updates (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3236`).
- The comment `/* Check this frequency table.*/` near `ftbl_gcc_qupv3_wrap1_qspi_ref_clk_src` is an explicit maintainability signal that at least one rate table may still need validation (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:596`).

## Test/Build Signals

- Build-time coverage comes from ordinary kernel compilation of the Qualcomm clock driver and type-checking against the common clock framework APIs used here. The file has no standalone unit tests or self-tests.
- Successful integration depends on dt-binding consistency, correct clock framework registration, and probe-time regmap access succeeding on SM8750 hardware (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3213`).
- Runtime smoke signals are implicit: probe must complete through `qcom_cc_really_probe()`, always-on branches must accept their enable writes, and DFS registration must succeed for the listed QUPV3 sources (`sources/linux/drivers/clk/qcom/gcc-sm8750.c:3217`, `sources/linux/drivers/clk/qcom/gcc-sm8750.c:3252`).
