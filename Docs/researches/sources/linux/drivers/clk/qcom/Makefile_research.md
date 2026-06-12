# Research: sources/linux/drivers/clk/qcom/Makefile

## Purpose
This Makefile maps Qualcomm clock-driver Kconfig symbols to the object files that are actually compiled into the kernel. For the subset in scope, it shows how CPU/APSS drivers and camera clock controllers enter the build.

## Important APIs/Data Structures
- `obj-$(CONFIG_COMMON_CLK_QCOM) += clk-qcom.o` establishes the shared Qualcomm clock support object used across this directory.
- `obj-$(CONFIG_QCOM_A53PLL) += a53-pll.o`
- `obj-$(CONFIG_QCOM_A7PLL) += a7-pll.o`
- `obj-$(CONFIG_QCOM_CLK_APCS_MSM8916) += apcs-msm8916.o`
- `obj-$(CONFIG_QCOM_CLK_APCC_MSM8996) += apcs-msm8996.o clk-cpu-8996.o clk-cbf-8996.o`
- `obj-$(CONFIG_QCOM_CLK_APCS_SDX55) += apcs-sdx55.o`
- `obj-$(CONFIG_IPQ_APSS_PLL) += apss-ipq-pll.o`
- `obj-$(CONFIG_IPQ_APSS_5424) += apss-ipq5424.o`
- `obj-$(CONFIG_IPQ_APSS_6018) += apss-ipq6018.o`
- `obj-$(CONFIG_CLK_KAANAPALI_CAMCC) += cambistmclkcc-kaanapali.o camcc-kaanapali.o`
- `obj-$(CONFIG_SM_CAMCC_8750) += cambistmclkcc-sm8750.o camcc-sm8750.o`

## Control Flow
There is no runtime logic; the kernel build system expands `obj-$(CONFIG_...)` according to the selected Kconfig symbols. The interesting behavior in this subset is grouping: enabling `CONFIG_CLK_KAANAPALI_CAMCC` builds both the main Kaanapali camera controller and its separate CAMBIST MCLK controller, and enabling `CONFIG_SM_CAMCC_8750` does the same for SM8750. Likewise, `CONFIG_QCOM_CLK_APCC_MSM8996` pulls in helper objects beyond `apcs-msm8996.o`, indicating the APCS/APCC support is split across multiple compilation units.

## Dependencies
- Depends indirectly on the symbol definitions in `drivers/clk/qcom/Kconfig`.
- Assumes the common Qualcomm clock framework object `clk-qcom.o` is available when `COMMON_CLK_QCOM` is enabled.
- Camera controller targets also implicitly depend on shared helpers included through `common.h`, `gdsc.h`, and the Qualcomm clock framework, although those relationships are encoded in source includes rather than Make syntax.

## Integration Points
- This file is the direct bridge between Kconfig selection and object inclusion.
- It reveals multi-object feature groupings that are not obvious from individual source files alone, especially for camera and MSM8996 CPU clock support.
- It also shows that the camera BIST controller sources are shipped as peers of the main CAMCC driver rather than private library objects.

## Risks
- Incorrect grouping here can build only part of a logical clock subsystem, which would leave DT compatibles with no matching provider or no supporting helper blocks.
- The MSM8996 line is especially coupled because one Kconfig symbol includes three object files; accidental edits could strand the top-level driver from required CPU or CBF support.
- Because camera features are grouped by SoC family, renaming a symbol or object without updating this file breaks discoverability at build time.

## Test/Build Signals
- The file provides the primary build signal for this subset: whether a given `CONFIG_` symbol yields the expected object list.
- There are no tests or phony validation targets here.
- The paired object mappings for Kaanapali and SM8750 are the clearest build-time signal that their camera stacks are intentionally split across multiple providers.
