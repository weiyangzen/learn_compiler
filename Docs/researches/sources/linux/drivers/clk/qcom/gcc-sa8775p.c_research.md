# Research: sources/linux/drivers/clk/qcom/gcc-sa8775p.c

## Purpose
This file implements the Global Clock Controller driver for the Qualcomm SA8775P SoC. It describes the GCC clock tree, reset lines, and power domains exposed by the SA8775P clock controller block, then registers them with the common Qualcomm clock framework during platform-driver probe. The source is a declarative hardware description plus a short probe routine that applies required always-on and memory-core settings before handing control to the generic registration path.

## Important APIs/data structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv`: define root GPLL clocks such as `gcc_gpll0`, `gcc_gpll1`, `gcc_gpll4`, `gcc_gpll5`, `gcc_gpll7`, and `gcc_gpll9`, plus the post-divider `gcc_gpll0_out_even`.
- `struct parent_map` and `struct clk_parent_data`: encode mux parent selections, combining on-chip PLL outputs with DT-supplied inputs like `DT_BI_TCXO`, `DT_SLEEP_CLK`, PCIe pipe clocks, UFS symbol clocks, and USB pipe clocks.
- `struct clk_rcg2`, `struct clk_branch`, `struct clk_regmap_mux`, `struct clk_regmap_phy_mux`, and `struct clk_regmap_div`: model programmable sources, gated branches, PHY-fed muxes, and read-only dividers. The file uses these to cover a wide SA8775P peripheral set, including QUPV3 wrappers, PCIe, UFS, USB, SDCC, EMAC, display, camera, GPU, and video clocks.
- `static struct clk_regmap *gcc_sa8775p_clocks[]`: the exported registry of all clock objects visible through the GCC binding indexes.
- `static const struct qcom_reset_map gcc_sa8775p_resets[]`: maps reset IDs to register offsets and, for some entries, bit positions plus delay requirements for assert/deassert sequencing.
- `static struct gdsc *gcc_sa8775p_gdscs[]`: publishes GDSCs for PCIe, UFS, USB, and EMAC power domains.
- `static const struct clk_rcg_dfs_data gcc_dfs_clocks[]`: lists QUPV3 serial clock sources that support dynamic frequency scaling registration.
- `static const struct regmap_config gcc_sa8775p_regmap_config` and `static const struct qcom_cc_desc gcc_sa8775p_desc`: package register-map limits plus clock/reset/GDSC tables for the common Qualcomm clock-controller helpers.
- Helper APIs used in probe:
  - `qcom_cc_map()`
  - `qcom_cc_register_rcg_dfs()`
  - `qcom_branch_set_clk_en()`
  - `qcom_branch_set_force_mem_core()`
  - `qcom_cc_really_probe()`

## Control flow
The file is dominated by static object construction. During boot, `core_initcall(gcc_sa8775p_init)` registers the platform driver. When a device tree node with compatible string `qcom,sa8775p-gcc` appears, `gcc_sa8775p_probe()` runs.

Probe first maps the hardware registers through `qcom_cc_map()`. If mapping succeeds, it registers DFS-capable RCGs for the QUP serial engines. It then forces a set of fabric and XO clocks to remain enabled, specifically camera, display, GPU configuration, and video support branches. After that, it sets `FORCE_MEM_CORE_ON` for `gcc_ufs_phy_ice_core_clk`, which indicates the UFS PHY ICE core needs memory-core retention semantics beyond ordinary branch enablement. Finally, it calls `qcom_cc_really_probe()` so the generic framework can publish clocks, resets, and GDSCs to the kernel.

There is no runtime policy logic beyond probe. After registration, consumers manipulate individual clocks through the common clock framework and power domains through the GDSC framework.

## Dependencies
- Linux kernel clock framework headers: `linux/clk-provider.h`
- Platform and OF infrastructure: `linux/platform_device.h`, `linux/of.h`, `linux/mod_devicetable.h`
- Register-map support: `linux/regmap.h`
- Qualcomm clock support headers from the same subsystem:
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
- Device-tree binding constants from `dt-bindings/clock/qcom,sa8775p-gcc.h`

The source relies on helper implementations and type definitions in the shared Qualcomm clock framework rather than implementing register programming manually in probe.

## Integration points
- Device tree integration happens through `gcc_sa8775p_match_table` with compatible string `qcom,sa8775p-gcc`.
- Clock consumers reference the exported clock IDs defined by the associated DT binding. The comment near the top makes the DT input-clock enum ordering part of the ABI.
- Reset consumers use `gcc_sa8775p_resets[]` through the Qualcomm reset controller integration in `qcom_cc_really_probe()`.
- Power-domain consumers integrate through `gcc_sa8775p_gdscs[]`, especially for PCIe, UFS, USB, and EMAC blocks.
- DFS registration targets the QUPV3 wrapper serial engines, so frequency changes for those RCGs can be coordinated through the Qualcomm DFS support.
- External PHY-generated clocks enter through `clk_regmap_phy_mux` and parent-data entries referencing DT clocks for PCIe, UFS, and USB pipe/symbol sources.

## Risks
- The file encodes many register offsets, bit masks, and branch addresses directly. Any SoC revision mismatch or copy/paste error can silently misroute clocks or resets.
- The DT parent ordering is explicitly required to match the binding order. If the binding enum changes without synchronized source updates, parent selection will become incorrect.
- Always-on clock enables in probe are policy decisions embedded in the driver. Missing one can break subsystem bring-up; enabling the wrong one can increase idle power.
- `qcom_branch_set_force_mem_core()` on the UFS PHY ICE core is a special-case retention requirement. If that clock or its semantics change, suspend/resume or storage bring-up could regress in ways that are hard to trace.
- The driver exposes a very large surface area across multiple subsystems. Integration bugs may appear as failures in consumers rather than obvious GCC probe failures.

## Test/build signals
- Build signal: this file should compile as part of the Qualcomm GCC driver set when the relevant kernel clock and platform configuration options are enabled. It depends on the SA8775P DT binding header and shared Qualcomm clock framework symbols.
- Probe success signal: the platform driver binds to `qcom,sa8775p-gcc`, `qcom_cc_map()` succeeds, DFS registration succeeds, and `qcom_cc_really_probe()` returns success.
- Functional signals implied by the source:
  - camera, display, GPU config, and video AHB/XO clocks remain enabled after probe
  - QUPV3 DFS-capable serial clocks register successfully
  - UFS PHY ICE core retains forced memory-core behavior
  - PCIe, UFS, USB, EMAC, and other consumers can acquire clocks/resets/GDSCs by their binding IDs
- Failure signals:
  - probe aborts immediately on regmap-mapping failure or DFS registration failure
  - downstream device failures can indicate incorrect parent maps, reset offsets, or GDSC definitions even if the GCC driver itself probes successfully
