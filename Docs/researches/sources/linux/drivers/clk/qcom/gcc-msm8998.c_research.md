# Research: sources/linux/drivers/clk/qcom/gcc-msm8998.c

## Purpose
This file implements the MSM8998 Global Clock Controller driver. It defines the SoC’s GCC clock tree, reset lines, and power domains as static kernel objects and publishes them through the Qualcomm clock-controller framework so downstream blocks can request rates, gates, resets, and domain votes by dt-binding ID.

## Important APIs and Data Structures
- `struct clk_alpha_pll` plus `struct clk_alpha_pll_postdiv` model five Fabia PLLs (`gpll0` through `gpll4`) and their even/main/odd/test post-divider outputs.
- `fabia_vco[]` captures the valid VCO operating ranges consumed by the Fabia PLL objects.
- `struct clk_rcg2` entries provide programmable roots for BLSP, GP clocks, HMSS clocks, PCIe aux, PDM, SDCC, TSIF, UFS, and USB3 domains. Some use `clk_rcg2_floor_ops` where floor-rate behavior matters.
- `struct clk_branch` entries gate most consumer-visible outputs and encode halt behavior, hardware clock gating (`hwcg_reg`, `hwcg_bit`), and vote semantics.
- `struct gdsc` entries describe the major power domains published by GCC, including PCIe, UFS, USB3, and LPASS vote domains.
- `static struct clk_regmap *gcc_msm8998_clocks[]`, `gcc_msm8998_gdscs[]`, and `gcc_msm8998_resets[]` provide the dt-binding indexed integration surfaces for clocks, power domains, and resets.
- `gcc_msm8998_desc` aggregates the regmap configuration and all exported tables for the common Qualcomm registration helpers.
- Probe relies on `qcom_cc_map()`, `regmap_update_bits()`, `regmap_write()`, and `qcom_cc_really_probe()`.

## Control Flow
Driver startup begins at `core_initcall(gcc_msm8998_init)`, which registers a `platform_driver` matched by `qcom,gcc-msm8998`. During `gcc_msm8998_probe()`, the driver maps the GCC register space with `qcom_cc_map()`. It then performs two pieces of board-independent hardware setup before registration: it sets `BIT(21)` in register `0x52008` to permit HMSS AHB low-power clock behavior, and it writes `0x10003` to `GCC_MMSS_MISC` and `GCC_GPU_MISC` to disable GPLL0 active input toward MMSS and GPU through those misc registers. After these pokes, `qcom_cc_really_probe()` registers the clock, reset, and GDSC inventory from `gcc_msm8998_desc`.

The rest of the file is data-driven runtime behavior. Consumers request rates through the exported RCG roots, gates are toggled through branch registers with SoC-specific halt policies, and resets/power-domain operations resolve through the indexed reset map and GDSC arrays.

## Dependencies
- Linux platform-driver, module, OF, regmap, and common clock framework infrastructure.
- Qualcomm clock-controller helper headers: `common.h`, `clk-regmap.h`, `clk-alpha-pll.h`, `clk-pll.h`, `clk-rcg.h`, `clk-branch.h`, `reset.h`, and `gdsc.h`.
- Device-tree constants from `dt-bindings/clock/qcom,gcc-msm8998.h`.

## Integration Points
- Device tree binds this driver through `qcom,gcc-msm8998`.
- All downstream consumers depend on the ID ordering in the clock and reset arrays, so the file is tightly coupled to the dt-binding header.
- GPU, MMSS, UFS, USB3, SDCC, BLSP, TSIF, PCIe, and LPASS-related drivers integrate through the exported clock and GDSC handles.
- The probe path includes explicit hardware programming beyond generic helper registration, so integration is not purely declarative.

## Risks
- The driver has a very large number of repetitive branch and RCG definitions. Index or offset mistakes can compile cleanly while misclocking a block at runtime.
- `regmap_update_bits()` is checked, but the two `regmap_write()` calls used to program `GCC_MMSS_MISC` and `GCC_GPU_MISC` ignore return values; partial probe success is therefore possible if those writes fail.
- Multiple PLL post-divider exports, mixed halt-check modes, and hardware clock-gating fields make the clock topology denser than MSM8996 and raise the risk of subtle parenting or gating regressions.
- The design assumes the Fabia PLL configuration and VCO ranges are correct for all consumers; incorrect post-divider relationships can propagate rate errors widely because many branches set `CLK_SET_RATE_PARENT`.

## Test/Build Signals
- There are no in-file tests; validation is implied by successful compilation, registration, and hardware bring-up.
- The source follows the standard Qualcomm GCC shape: static clock tables, OF match table, one probe function, and module metadata.
- Compile-time signals are strong because `ARRAY_SIZE()` is used for exported tables and the descriptor is assembled from statically typed structures.
- Runtime success depends on MMIO accessibility up to `0x8f000`, correct compatible matching, and successful helper registration via `qcom_cc_really_probe()`.
- The custom probe writes are an important runtime signal: if those register values are not appropriate for a board or future silicon revision, the generic registration path can still succeed while behavior remains wrong.
