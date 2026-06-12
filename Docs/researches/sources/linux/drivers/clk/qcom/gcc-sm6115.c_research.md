# Research: sources/linux/drivers/clk/qcom/gcc-sm6115.c

## Purpose

This file defines the Global Clock Controller driver for the Qualcomm SM6115/SM4250 family. Its job is to describe the SoC clock tree, reset lines, and power domains in static data, then register those resources with the common Qualcomm clock-controller framework during platform probe.

## Important APIs and Data Structures

- `struct clk_alpha_pll` and `struct clk_alpha_pll_postdiv` describe the root GPLL blocks and their post-divided outputs. `sm6115` uses explicit PLL configuration records for `gpll8`, `gpll9`, `gpll10`, and `gpll11`, including VCO tables and `alpha_pll_config` values applied at probe time.
- `struct parent_map` and `struct clk_parent_data` arrays encode mux selections for many root clock generators. The file uses a large set of parent maps to express which PLL or crystal source can feed each programmable clock.
- `struct freq_tbl` plus `struct clk_rcg2` define programmable RCG sources for camera, QUPV3 serial engines, SDCC, UFS, USB, GP clocks, and video clocks. These tables are the main per-clock rate policy encoded in the file.
- `struct clk_branch` instances gate the downstream functional clocks. Their `halt_check` modes vary by hardware block, using modes such as `BRANCH_HALT`, `BRANCH_HALT_DELAY`, `BRANCH_HALT_VOTED`, and `BRANCH_HALT_SKIP`.
- `struct clk_regmap_div` is used where the hardware exposes divider stages outside a simple branch or RCG abstraction, for example the USB UTMI post-divider and display/GPU GPLL0 divider paths.
- `struct gdsc` instances model power domains for camera, UFS PHY, USB3, Venus/VCodec, and MMU TBU votes.
- `struct qcom_reset_map` describes the reset-register offsets exported through the reset-controller interface.
- `struct qcom_cc_desc` is the top-level descriptor passed into the common registration helpers. It binds the regmap config, clock table, reset table, and GDSC table together.

## Control Flow

The module is registered with `subsys_initcall`, which installs a `platform_driver` matching the device tree compatible string `qcom,gcc-sm6115`.

At probe time, `gcc_sm6115_probe()` performs a short but important sequence:

1. `qcom_cc_map()` creates the regmap view over the controller MMIO space using `gcc_sm6115_desc`.
2. `qcom_cc_register_rcg_dfs()` registers DFS support for the six `gcc_qupv3_wrap0_s*_clk_src` RCGs, allowing dynamic frequency scaling integration for the QUPV3 wrapper.
3. `clk_alpha_pll_configure()` programs `gpll8`, `gpll9`, `gpll10`, and `gpll11` from their local configuration structs before the full clock tree is exposed.
4. `qcom_cc_really_probe()` registers clocks, resets, and power domains with the kernel clock and reset frameworks.

Most of the file itself is declarative. Control flow inside the running system comes from consumers requesting rates or enabling clocks through the common clock framework, which then traverses the parent maps, RCG tables, dividers, and branch gates defined here.

## Dependencies

- Linux frameworks: platform bus, device tree matching, regmap, common clock framework, reset controller framework.
- Qualcomm clock framework headers: `clk-alpha-pll.h`, `clk-branch.h`, `clk-pll.h`, `clk-rcg.h`, `clk-regmap.h`, `clk-regmap-divider.h`, `common.h`, `gdsc.h`, and `reset.h`.
- Device-tree clock ID contract: `<dt-bindings/clock/qcom,gcc-sm6115.h>`. The large `gcc_sm6115_clocks[]` array depends on those IDs staying aligned with the exported ABI.
- Firmware clock names such as `"bi_tcxo"` are assumed to be available to seed the root PLLs.

## Integration Points

- Device tree integration is through `gcc_sm6115_match_table` and the `"qcom,gcc-sm6115"` compatible string.
- Downstream drivers consume the exported clock IDs, resets, and GDSCs using the indices from `qcom,gcc-sm6115.h`.
- Camera, storage, USB, GPU, display, video, and serial subsystems integrate through their dedicated RCG and branch entries in `gcc_sm6115_clocks[]`.
- The six QUPV3 wrapper DFS registrations are a notable integration hook: the file does not just expose fixed clock topology, it opts specific RCGs into Qualcomm DFS behavior.
- Probe-time PLL programming means this driver is also responsible for establishing initial PLL operating parameters for several performance-sensitive domains before consumers start requesting rates.

## Risks

- The file is index-heavy. Any mismatch between `gcc_sm6115_clocks[]`, `gcc_sm6115_resets[]`, `gcc_sm6115_gdscs[]`, and the dt-binding header can silently wire consumers to the wrong resource.
- Probe success depends on the explicit PLL programming sequence. If a configuration struct is incorrect, failures may only appear later as unstable rates or peripheral bring-up issues rather than an immediate probe error.
- `BRANCH_HALT_SKIP` entries for some PHY path clocks reduce software visibility into real hardware halt status, so enable/disable sequencing bugs can be harder to detect.
- Large parent/frequency tables are easy to regress during edits because the semantics are encoded in raw register selections and dividers rather than higher-level validation logic.
- The GDSC and reset mappings are offset-based constants. Incorrect offsets would break power or reset sequencing across unrelated consumers.

## Test/Build Signals

- Build-time signals come from strong static structure usage: `ARRAY_SIZE`-backed descriptor counts, typed clock structs, and the dt-binding-indexed arrays. Compile errors are likely if enum IDs or helper APIs drift.
- Runtime registration success is concentrated in `gcc_sm6115_probe()`: failures from `qcom_cc_map()` or `qcom_cc_register_rcg_dfs()` are returned directly, so boot logs should clearly show probe failure at those stages.
- The file contains no in-file self-tests. Practical validation would come from successful platform-driver binding, correct clock registration, and working consumers in camera, QUPV3, SDCC, UFS, USB3, display, GPU, and video paths.
- The presence of `MODULE_DEVICE_TABLE`, `MODULE_ALIAS`, and `MODULE_DESCRIPTION` provides standard module integration signals but does not validate the large declarative clock inventory itself.
