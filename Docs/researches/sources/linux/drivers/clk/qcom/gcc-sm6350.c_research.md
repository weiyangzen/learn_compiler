# Research: sources/linux/drivers/clk/qcom/gcc-sm6350.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SM6350 SoC. It describes the GCC clock tree, reset lines, and power domains exposed by the GCC register block, then registers that description with the common Qualcomm clock-controller framework during platform probe.

## Important APIs/Data Structures
- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` define the top-level GPLL0, GPLL6, GPLL7, and their exported post-divider outputs. These PLL objects are the root parents for many derived clocks.
- `struct parent_map`, `struct clk_parent_data`, and `struct freq_tbl` encode parent selection and supported frequencies for the many `struct clk_rcg2` root clock generators such as QUPV3 serial engines, SDCC, UFS PHY, and USB sources.
- `struct clk_regmap_div` is used for read-only divider views, notably `gcc_gpu_gpll0_main_div_clk_src` and `gcc_npu_pll0_main_div_clk_src`, which expose hardware-programmed GPLL0 divisions to downstream consumers.
- `struct clk_branch` instances model the gate clocks for functional blocks including camera, display, GPU, NPU, QUPV3, storage, UFS, USB, and video.
- `struct gdsc` instances represent switchable power domains for USB30, UFS PHY, and two MMNOC MMU TBU votes.
- `gcc_sm6350_clocks[]`, `gcc_sm6350_gdscs[]`, and `gcc_sm6350_resets[]` are the central registration tables consumed by `struct qcom_cc_desc gcc_sm6350_desc`.
- `gcc_dfs_clocks[]` lists the DFS-capable QUPV3 source clocks registered through `qcom_cc_register_rcg_dfs()`.

## Control Flow
The file is largely declarative: it builds PLLs, mux/divider-backed root generators, branch gates, GDSCs, reset mappings, and the final descriptor. Runtime behavior is concentrated in `gcc_sm6350_probe()`.

`gcc_sm6350_probe()` calls `qcom_cc_map()` to map the GCC register space and produce a `regmap`. It then writes two MISC registers with `regmap_update_bits()` to disable GPLL0 active inputs into the NPU and GPU paths, which means those consumers are expected to use the explicitly modeled divided sources instead of the direct active input path. After that, it registers dynamic frequency scaling hooks for the QUPV3 root generators via `qcom_cc_register_rcg_dfs()`. If DFS registration succeeds, it hands the fully described controller to `qcom_cc_really_probe()`, which publishes the clocks, resets, and power domains to the rest of the kernel.

Driver lifetime is conventional: `core_initcall(gcc_sm6350_init)` registers the platform driver early, the OF match table binds `"qcom,gcc-sm6350"`, and `module_exit()` unregisters the driver.

## Dependencies
- Linux clock framework types from `<linux/clk-provider.h>`.
- Qualcomm clock building blocks from local headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock IDs from `<dt-bindings/clock/qcom,gcc-sm6350.h>`.
- Qualcomm common clock-controller helpers: `qcom_cc_map()`, `qcom_cc_register_rcg_dfs()`, and `qcom_cc_really_probe()`.
- Register access through `regmap`.

## Integration Points
- Device tree integration is through the compatible string `"qcom,gcc-sm6350"` and the clock/reset IDs defined in the SM6350 GCC dt-binding header.
- Consumers elsewhere in the kernel resolve clocks by the indexes populated in `gcc_sm6350_clocks[]`; this file exports both source clocks and branch clocks, so clients can request either high-level functional clocks or lower-level programmable roots.
- Reset consumers depend on `gcc_sm6350_resets[]`, which maps BCR IDs for QUSB2 PHYs, SDCC, UFS PHY, and USB3 blocks.
- Power-domain consumers integrate through `gcc_sm6350_gdscs[]`, especially USB30 and UFS PHY domains.
- DFS support is wired only for the QUPV3 serial-engine source clocks, so serial drivers using those roots can participate in runtime frequency changes through the common DFS path.

## Risks
- The file is register-address dense and almost entirely table-driven, so copy/paste mistakes in offsets, halt registers, parent maps, or frequency tables would silently misroute clocks or cause hangs.
- The probe path performs hard-coded MISC register writes for GPU and NPU clock routing. If the bit semantics differ across revisions, this driver could steer those domains onto unexpected parents without any local validation.
- `clk_regmap_div_ro_ops` is used for GPU/NPU divider-backed sources, which assumes firmware or boot ROM has already programmed the underlying divider values correctly.
- DFS registration covers only the QUPV3 roots. If another consumer expects DFS-capable behavior, it will not get it from this file.
- The descriptor does not expose a separate `clk_hw` array, so every exported object goes through `clk_regmap`; that is fine here, but it means any future non-regmap clock export would require descriptor changes similar to SM7150.

## Test/Build Signals
- Build-time signals include successful compilation against the local Qualcomm clock framework headers and the presence of `MODULE_DEVICE_TABLE`, `MODULE_DESCRIPTION`, and GPLv2 licensing metadata.
- Runtime success is indicated by `gcc_sm6350_probe()` reaching `qcom_cc_really_probe()` without errors from `qcom_cc_map()` or `qcom_cc_register_rcg_dfs()`.
- Because this file has no self-tests, practical validation would come from boot logs showing the GCC driver binds, plus functional bring-up of QUPV3, SDCC, UFS, USB, camera, display, GPU, NPU, and video consumers that rely on the registered clocks and resets.
