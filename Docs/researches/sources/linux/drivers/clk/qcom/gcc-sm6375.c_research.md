# Research: sources/linux/drivers/clk/qcom/gcc-sm6375.c

## Purpose
This file implements the Qualcomm Global Clock Controller driver for the SM6375 SoC. It models a broader GCC clock topology than SM6350, including camera, display, GPU, video/venus, UFS, USB, SDCC, QUPV3, and multiple PLL variants, and then registers those clocks, resets, and GDSCs through the Qualcomm common clock-controller framework.

## Important APIs/Data Structures
- `struct clk_alpha_pll` is used for a large PLL set: GPLL0, GPLL1, GPLL3, GPLL4, GPLL5, GPLL6, GPLL7, GPLL8, GPLL9, GPLL10, and GPLL11. The file distinguishes PLL families with `lucid_vco[]`, `zonda_vco[]`, and matching `clk_*_pll_configure()` calls.
- `struct alpha_pll_config` objects such as `gpll8_config`, `gpll9_config`, `gpll10_config`, and `gpll11_config` capture explicit PLL programming data applied at probe time.
- `struct clk_alpha_pll_postdiv` exports even, odd, or main post-divided outputs from selected PLLs, increasing the set of usable parents for downstream roots.
- `struct clk_rcg2` plus `struct freq_tbl` define programmable roots for camera subsystem clocks, QUPV3 serial engines, SDCC, UFS PHY, USB, CPU AHB, GP clocks, and video/venus clocks.
- `struct clk_regmap_div` provides read-only post-divider views for `gcc_cpuss_ahb_postdiv_clk_src` and `gcc_usb30_prim_mock_utmi_postdiv_clk_src`.
- `struct clk_branch` gates nearly every functional consumer, especially the camera stack (`camss_*`), video/venus blocks, GPU, display, storage, and interconnect-facing clocks.
- `struct gdsc` instances cover USB30, UFS PHY, camera top, venus, vcodec0, and several MMU/TBU vote domains.
- `gcc_sm6375_clocks[]`, `gcc_sm6375_resets[]`, `gcc_sm6375_gdscs[]`, and `gcc_dfs_clocks[]` feed the final `struct qcom_cc_desc gcc_sm6375_desc`.

## Control Flow
Like the other Qualcomm GCC drivers, most of the file is declarative clock topology. The probe path adds the file-specific runtime behavior.

`gcc_sm6375_probe()` starts by mapping the controller registers through `qcom_cc_map()`. It then registers DFS support for the QUPV3 serial-engine source clocks using `qcom_cc_register_rcg_dfs()`. Before final registration, it forces a small always-on set with `qcom_branch_set_clk_en()` for camera XO, CPUSS GNOC, and display XO, which implies those paths must survive normal gating for system stability or display/camera availability.

The probe then explicitly programs several PLLs: `clk_lucid_pll_configure()` is called for GPLL10, GPLL11, and GPLL8, while `clk_zonda_pll_configure()` is called for GPLL9. Only after those writes does the driver call `qcom_cc_really_probe()`, so the common framework sees the clocks after essential PLL initialization has been applied.

Initialization is registered with `subsys_initcall(gcc_sm6375_init)`, the OF binding uses `"qcom,sm6375-gcc"`, and module exit unregisters the platform driver.

## Dependencies
- Linux platform clock framework headers including `<linux/clk-provider.h>`, `<linux/of.h>`, and `<linux/regmap.h>`.
- Local Qualcomm clock headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `clk-regmap-mux.h`, `clk-regmap-phy-mux.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock IDs from `<dt-bindings/clock/qcom,sm6375-gcc.h>`.
- Qualcomm common clock-controller helper APIs for mapping, DFS registration, branch forcing, PLL programming, and final probe handoff.

## Integration Points
- OF matching binds this driver to `"qcom,sm6375-gcc"`.
- Clock consumers depend on the IDs exported through `gcc_sm6375_clocks[]`, which include not only branch clocks but also many source clocks and PLL outputs needed by camera and video pipelines.
- Reset consumers use `gcc_sm6375_resets[]`, which covers MMSS, USB, PHY, SDCC, QUPV3 wrappers, PDM, GPU, UFS PHY, camera, venus, vcodec, and video interface blocks.
- Power-domain integration happens through `gcc_sm6375_gdscs[]`, notably for camera top and video/codec domains in addition to USB30 and UFS PHY.
- The camera-heavy clock tree makes this file a direct integration point for CAMSS, TFE, CSID, CCI, and MCLK consumers, while `gcc_video_venus_clk_src` and related branches integrate with video/venus blocks.
- DFS is again limited to QUPV3 serial-engine roots, enabling runtime rate transitions for those peripheral clocks.

## Risks
- This is the most topology-dense of the three files, which raises the risk of table skew between parent maps, parent data arrays, frequency tables, and exported indexes.
- Some PLLs are only described, while others are also explicitly configured in probe. That split means maintenance errors can arise if a new dependency on an unconfigured PLL is introduced without adding the required programming call.
- The always-on branch enables are hard-coded register writes without conditionals; they assume those clocks should always be forced on for all supported boards using this compatible.
- Camera and video trees are especially sensitive to parent/frequency mismatches because many clocks have tightly constrained rates; malformed frequency tables would likely surface as runtime pipeline failures rather than compile-time errors.
- The inclusion of `clk-regmap-phy-mux.h` suggests support for PHY-oriented mux handling in this family, so future edits need to preserve any expected parent semantics even if this file’s current probe path does not directly reference a special PHY mux helper.

## Test/Build Signals
- Build health depends on successful compilation against the SM6375 dt-binding header and the Qualcomm clock framework headers, plus correct structure initialization for the large descriptor tables.
- Runtime success is visible when `gcc_sm6375_probe()` completes the DFS registration, always-on branch setup, PLL configuration calls, and final `qcom_cc_really_probe()` without returning an error.
- Functional validation signals would come from camera, display, GPU, SDCC, UFS, USB, and video blocks acquiring clocks successfully, with special attention to camera sensor timers, MCLKs, TFE clocks, and venus/video clocks because those represent the richest programmable subtrees in this file.
