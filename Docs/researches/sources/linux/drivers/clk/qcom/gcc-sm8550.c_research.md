# Research: sources/linux/drivers/clk/qcom/gcc-sm8550.c

## Purpose

This file implements the Global Clock Controller driver for the Qualcomm SM8550 platform. It describes the SoC's clock tree, reset lines, and power domains for GCC-managed peripherals, then registers that description with the common Qualcomm clock controller framework so device tree consumers can request named clocks, resets, and GDSCs.

## Important APIs/Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the root GPLL sources such as `gcc_gpll0`, `gcc_gpll4`, `gcc_gpll7`, `gcc_gpll9`, and the derived `gcc_gpll0_out_even`. These are fixed-parent PLL objects rooted in `DT_BI_TCXO`.
- `struct parent_map` plus `struct clk_parent_data` arrays encode hardware mux selector values and the corresponding DT or internal clock parents. The file uses several variants to switch between TCXO, sleep clock, GPLLs, and PHY-provided pipe/symbol clocks.
- `struct clk_rcg2` objects model programmable root clock generators with frequency tables. Representative examples include `gcc_gp1_clk_src`, PCIe auxiliary/rechange sources, QUPv3 serial engine sources, SDCC/UFS/USB sources, and video/display sources.
- `struct clk_regmap_phy_mux` and `struct clk_regmap_mux` represent muxes fed by external PHY clocks, for example `gcc_pcie_0_pipe_clk_src`, `gcc_pcie_1_pipe_clk_src`, `gcc_pcie_1_phy_aux_clk_src`, and the UFS/USB PHY symbol and pipe selectors.
- `struct clk_branch`, `struct clk_regmap_div`, and related branch/divider objects fan out the RCG and PLL sources into per-block interface, AXI, sleep, and peripheral clocks. The exported registry `gcc_sm8550_clocks[]` maps the dt-binding clock IDs to these `clk_regmap` instances.
- `struct qcom_reset_map gcc_sm8550_resets[]` describes block reset registers and some bit-specific asynchronous reset entries such as the video AXI resets with `udelay`.
- `struct gdsc` instances define power domains for PCIe, UFS PHY, and USB blocks. PCIe GDSCs are votable and use `collapse_ctrl = 0x52020` with specific `collapse_mask` bits; UFS/USB domains rely on their own `gdscr` registers.
- `struct qcom_cc_desc gcc_sm8550_desc` packages the clocks, resets, GDSCs, and `regmap_config` for the common probe helper.

## Control Flow

1. File scope statics declare the full hardware model: PLL roots, parent maps, frequency tables, RCGs, muxes, dividers, branches, reset mappings, DFS-capable RCGs, and GDSCs.
2. `gcc_sm8550_probe()` starts by calling `qcom_cc_map(pdev, &gcc_sm8550_desc)` to create a regmap over the GCC register block.
3. The probe then enables DFS support for selected QUPv3 serial engine roots through `qcom_cc_register_rcg_dfs(regmap, gcc_dfs_clocks, ARRAY_SIZE(gcc_dfs_clocks))`.
4. It performs SM8550-specific register programming before registration:
   - sets `BIT(14)` in `gcc_ufs_phy_ice_core_clk.halt_reg` to force the UFS PHY ICE core memory on;
   - marks camera, display, GPU config AHB, and video AHB/XO branches as always enabled via `qcom_branch_set_clk_en()`;
   - writes `0` to `0x52024` to clear `GDSC_SLEEP_ENA_VOTE`, preventing sleep from automatically removing votes.
5. Finally `qcom_cc_really_probe(&pdev->dev, &gcc_sm8550_desc, regmap)` registers the clocks/resets/power domains with the kernel clock and genpd frameworks.
6. Driver lifetime is standard platform-driver flow: `subsys_initcall(gcc_sm8550_init)` registers the driver, the OF match table binds `"qcom,sm8550-gcc"`, and `module_exit()` unregisters it.

## Dependencies

- Linux clock framework headers: `linux/clk-provider.h` and Qualcomm clock helper headers `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap*.h`.
- Qualcomm power/reset helpers from `gdsc.h` and `reset.h`.
- Device tree binding constants from `dt-bindings/clock/qcom,sm8550-gcc.h`; the exported array ordering depends on these IDs staying aligned.
- Platform/regmap/device-model infrastructure from `linux/platform_device.h`, `linux/regmap.h`, `linux/of.h`, and `linux/module.h`.
- Qualcomm common clock-controller helper APIs such as `qcom_cc_map`, `qcom_cc_register_rcg_dfs`, and `qcom_cc_really_probe`, which are declared in the included local clock support headers and used as the integration layer to the rest of the kernel.

## Integration Points

- Device tree nodes with compatible string `"qcom,sm8550-gcc"` bind to this driver and expose the clock/reset/power-domain IDs defined by `qcom,sm8550-gcc.h`.
- Consumer drivers for PCIe, USB, UFS, QUPv3, display, camera, GPU, video, and storage blocks depend on the names and array positions in `gcc_sm8550_clocks[]`, `gcc_sm8550_resets[]`, and `gcc_sm8550_gdscs[]`.
- PHY-sourced muxes integrate external providers declared in DT, including PCIe pipe clocks, PCIe PHY AUX, UFS symbol clocks, and USB3 pipe clocks. Misdeclared parent ordering would break runtime parent selection.
- DFS registration specifically integrates with QUPv3 serial-engine clocking so frequency changes can be managed through the RCG DFS mechanism rather than fixed one-time programming.
- The always-on branch votes and GDSC vote register programming influence system-wide low-power behavior, so this file also integrates with suspend/resume and interconnect/peripheral bring-up paths indirectly.

## Risks

- The driver is heavily table-driven. A wrong index in `gcc_sm8550_clocks[]`, parent maps, or reset arrays would compile cleanly but expose the wrong clock/reset to every DT consumer.
- Several clocks depend on external PHY parents or alternate sources such as sleep clock and GPLL outputs. Incorrect parent-map selector values would show up as link training, storage, or USB failures rather than obvious probe failures.
- Probe-side hardcoded writes are SoC-specific and fragile. The UFS memory-force bit, always-on branch enables, and `GDSC_SLEEP_ENA_VOTE` clear must match silicon expectations; otherwise suspend behavior or peripheral retention can regress.
- The file uses many fixed register offsets and shared helpers with little local validation. If the dt-binding header or hardware manuals change without matching source updates, the mismatch will not be caught automatically.
- The DFS registration list is selective. Missing a DFS-capable QUP source could cause runtime frequency scaling inconsistencies, while registering the wrong RCG would affect serial engine operation.

## Test/Build Signals

- Build signal: this file should compile as part of the Qualcomm clock controller objects, so obvious structure/API mismatches would surface through kernel builds for ARM64 Qualcomm configs that enable GCC/QCOM clock drivers.
- Binding signal: successful probing requires an SM8550 device tree node with compatible `"qcom,sm8550-gcc"` and the expected external clock inputs in the same order as the local DT parent enums.
- Runtime signal: a healthy probe must complete `qcom_cc_map`, DFS registration, and `qcom_cc_really_probe()` without errors; failures would typically prevent dependent peripheral drivers from getting their clocks or resets.
- Functional signal: PCIe, UFS, USB3, QUPv3, display, camera, GPU, and video consumers should be able to enable their GCC clocks and deassert resets. Low-power regressions would likely implicate the always-on branch votes or GDSC sleep-vote programming in this driver.
