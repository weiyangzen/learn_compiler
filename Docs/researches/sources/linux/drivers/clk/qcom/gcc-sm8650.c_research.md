# Research: sources/linux/drivers/clk/qcom/gcc-sm8650.c

## Purpose

This file implements the Qualcomm Global Clock Controller driver for the SM8650 SoC. Like the SM8550 variant, it defines the GCC-owned clock sources, branches, resets, and power domains, then publishes them through the shared Qualcomm clock-controller framework for use by device tree clients.

## Important APIs/Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define a larger root-source set than SM8550. In addition to `gcc_gpll0`, `gcc_gpll4`, `gcc_gpll7`, and `gcc_gpll9`, this file adds `gcc_gpll1`, `gcc_gpll3`, `gcc_gpll6`, and always-on counterparts such as `gcc_gpll0_ao`, `gcc_gpll1_ao`, `gcc_gpll3_ao`, `gcc_gpll4_ao`, `gcc_gpll6_ao`, `gcc_gpll7_ao`, `gcc_gpll9_ao`, plus `gcc_gpll0_out_even_ao`. The DT parent enum also distinguishes `DT_BI_TCXO` from `DT_BI_TCXO_AO`.
- Parent-selection metadata again uses `struct parent_map` and `struct clk_parent_data`, but SM8650 introduces additional mappings to route both normal and AO PLL outputs into consumers.
- `struct clk_rcg2` objects implement the programmable roots for general-purpose clocks, PCIe, PDM, QUPv3, SDCC, UFS, USB, display, video, and other subsystem clocks. The file contains additional QSPI-related RCGs compared with SM8550, reflected in DFS registration.
- `struct clk_regmap_phy_mux` and `struct clk_regmap_mux` model muxes sourced by PCIe pipe, PCIe PHY AUX, UFS symbol, and USB3 PHY clocks, with hardware selectors different from SM8550's parent maps.
- `struct clk_branch` and related regmap-backed branch/divider objects provide the fanout leaf clocks. `gcc_sm8650_clocks[]` is the exported clock-ID-to-object table and includes additional GPLL IDs not present in SM8550.
- `struct qcom_reset_map gcc_sm8650_resets[]` describes the register offsets for peripheral block resets and special asynchronous reset bits.
- `struct gdsc` objects define the same broad domain set as SM8550, but some power-status semantics differ: PCIe domains remain votable with `collapse_ctrl = 0x5214c`, while USB power domains use `PWRSTS_RET_ON` instead of the `PWRSTS_OFF_ON` setting used on SM8550.
- `struct qcom_cc_desc gcc_sm8650_desc` ties together the regmap config, clocks, resets, and GDSCs for common registration.

## Control Flow

1. Static declarations build the entire SM8650 GCC model: AO/non-AO PLL roots, mux parent maps, frequency tables, RCGs, branches, reset descriptors, DFS metadata, and GDSCs.
2. `gcc_sm8650_probe()` maps the hardware registers using `qcom_cc_map(pdev, &gcc_sm8650_desc)`.
3. The probe registers DFS support for a broader set of QUPv3 roots than SM8550 through `qcom_cc_register_rcg_dfs()`, including wrap1 and wrap3 QSPI reference sources in addition to several serial-engine clocks.
4. It applies SoC-specific runtime policy before final registration:
   - keeps camera, display, GPU config AHB, and video AHB/XO branches permanently enabled via `qcom_branch_set_clk_en()`;
   - forces memory-core retention for both `gcc_ufs_phy_ice_core_clk` and `gcc_ufs_phy_axi_clk` using `qcom_branch_set_force_mem_core(..., true)`;
   - clears sleep-vote auto-removal by writing `0` to register `0x52150`.
5. `qcom_cc_really_probe(&pdev->dev, &gcc_sm8650_desc, regmap)` then registers the clock/reset/power-domain description with the kernel frameworks.
6. The driver is bound through the `"qcom,sm8650-gcc"` OF match entry and is registered at subsystem-init time via `subsys_initcall(gcc_sm8650_init)`.

## Dependencies

- Linux clock provider, module, platform-device, regmap, and OF/device-table infrastructure from the standard kernel headers included at the top of the file.
- Qualcomm clock helper implementations from `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, and `clk-regmap-phy-mux.h`.
- Reset and power-domain helper definitions from `reset.h` and `gdsc.h`.
- Device tree binding constants from `dt-bindings/clock/qcom,sm8650-gcc.h`; the file comment explicitly notes that DT clock order must match the binding order.
- Qualcomm common clock-controller helper APIs such as `qcom_cc_map`, `qcom_cc_register_rcg_dfs`, `qcom_branch_set_clk_en`, `qcom_branch_set_force_mem_core`, and `qcom_cc_really_probe`.

## Integration Points

- The platform driver binds to GCC nodes with compatible `"qcom,sm8650-gcc"` and exports the clock/reset/GDSC IDs expected by SM8650 device trees.
- Peripheral drivers across PCIe, USB3, UFS, serial/QUPv3, PDM, display, camera, GPU, and video blocks consume entries from `gcc_sm8650_clocks[]`, `gcc_sm8650_resets[]`, and `gcc_sm8650_gdscs[]`.
- AO PLL definitions integrate the GCC driver with an always-on clock topology. Consumers and parent maps can reference either standard or AO roots, which is an architectural difference from SM8550.
- External PHY-provided parents from DT remain integration points for PCIe pipe clocks, PCIe PHY AUX, UFS symbol clocks, and USB pipe clocks, so the binding between external providers and local mux definitions is critical.
- DFS registration integrates with dynamic frequency switching for selected QUPv3 sources, including QSPI reference roots that are unique to this file’s DFS list.
- Probe-time branch enables, force-mem-core settings, and sleep-vote register writes integrate the clock driver with system power-management policy and storage-link stability requirements.

## Risks

- This file is even more table-dense than SM8550 because it carries both AO and non-AO root sources. Index/order mistakes in the clock table or DT parent enums are easy to introduce and hard to detect until runtime.
- The explicit comment about DT binding order is significant: if `dt-bindings/clock/qcom,sm8650-gcc.h` and the local clock arrays diverge, consumers will silently receive the wrong clock handles.
- AO PLL and non-AO PLL coexistence increases the chance of selecting the wrong power domain or parent source, especially in mux parent tables reused across many RCGs.
- Probe writes encode silicon policy in hardcoded offsets: always-on branches, UFS force-mem-core settings, and the `0x52150` sleep-vote register all affect suspend/resume and storage reliability.
- GDSC behavior differs from SM8550, especially for USB domains using `PWRSTS_RET_ON`. Porting assumptions between the two drivers without checking these flags could break retention or power-collapse expectations.
- The DFS list is selective and now includes QSPI reference sources. Omissions or wrong entries would affect runtime scaling behavior for serial/QSPI blocks without necessarily causing a probe-time failure.

## Test/Build Signals

- Build signal: the file should compile in Qualcomm ARM64 kernel configurations that enable the GCC QCOM clock drivers; type/layout mismatches with common clock helpers would be caught at build time.
- Binding signal: successful use depends on an SM8650 DT node with compatible `"qcom,sm8650-gcc"` and correctly ordered parent inputs, including both `BI_TCXO` and `BI_TCXO_AO`.
- Probe signal: runtime success requires `qcom_cc_map()`, DFS registration, force-mem-core programming, and `qcom_cc_really_probe()` to complete without errors.
- Functional signal: consumers for PCIe, UFS, USB, QUPv3/QSPI, display, camera, GPU, and video should be able to prepare/enable clocks, assert/deassert resets, and attach power domains through the exported IDs.
- Power-management signal: suspend/resume stability and UFS reliability are useful indicators because this driver explicitly programs always-on branches, GDSC sleep-vote behavior, and memory-core retention policy.
