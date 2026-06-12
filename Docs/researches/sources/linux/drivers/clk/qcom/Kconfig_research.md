# Research: sources/linux/drivers/clk/qcom/Kconfig

## Purpose
This Kconfig file is the menu-level feature switchboard for Qualcomm clock drivers. For the subset in scope, it defines which APCS/APSS PLL and camera clock controller drivers can be built, along with their dependency and selection relationships.

## Important APIs/Data Structures
- `menuconfig COMMON_CLK_QCOM` gates the Qualcomm clock-driver subtree.
- `config QCOM_A53PLL`, `QCOM_A7PLL`, `QCOM_CLK_APCS_MSM8916`, `QCOM_CLK_APCC_MSM8996`, `QCOM_CLK_APCS_SDX55`, `IPQ_APSS_PLL`, `IPQ_APSS_5424`, and `IPQ_APSS_6018` control the CPU/APSS-facing drivers in this work item.
- `config CLK_KAANAPALI_CAMCC` and `config SM_CAMCC_8750` control the Kaanapali and SM8750 camera-related drivers in this work item.
- Dependency metadata is substantive here: for example `QCOM_CLK_APCS_MSM8916` depends on `QCOM_APCS_IPC || COMPILE_TEST`, `QCOM_CLK_APCC_MSM8996` depends on `ARM64`, and `IPQ_APSS_6018` depends on both `QCOM_APCS_IPC || COMPILE_TEST` and `QCOM_SMEM`.

## Control Flow
There is no runtime control flow; the file drives compile-time inclusion. A user selects a symbol, dependency resolution determines visibility, and `select` clauses automatically pull in prerequisite Qualcomm clock blocks. In this subset, `CLK_KAANAPALI_CAMCC` selects `CLK_KAANAPALI_GCC`, `SM_CAMCC_8750` selects `SM_GCC_8750`, and both `IPQ_APSS_5424` and `IPQ_APSS_6018` select `IPQ_APSS_PLL`, which ensures the APSS controller drivers are built alongside the PLL provider they consume.

## Dependencies
- Generic Kconfig infrastructure and the enclosing `COMMON_CLK_QCOM` menu.
- Architecture guards such as `ARM`, `ARM64`, and `COMPILE_TEST`.
- Qualcomm subsystem prerequisites including `QCOM_APCS_IPC`, `QCOM_SMEM`, `INTERCONNECT`, and `QCOM_KRYO_L2_ACCESSORS`.

## Integration Points
- The symbol names here map directly to object inclusions in `drivers/clk/qcom/Makefile`.
- Help text documents intended use cases: higher CPU frequencies for A53/A7 PLLs, CPUfreq support for APCS/APSS controllers, and camera functionality for Kaanapali/SM8750 CAMCC families.
- Select clauses encode cross-driver integration, especially between controller blocks and their required GCC or PLL support.

## Risks
- Mis-specified dependencies here prevent otherwise-correct drivers from being buildable or probeable.
- Aggressive `select` usage can force in support code unexpectedly, which matters because several drivers in this subset assume parent clocks or regmaps exist.
- The file contains many adjacent Qualcomm clock options; maintaining the exact symbol-to-object mapping requires care to avoid silent build drift.

## Test/Build Signals
- The presence of `tristate` entries means these drivers can build as built-ins or modules when allowed by dependencies.
- Dependency and `select` clauses are the main build-time validation signals visible in this file; there are no runtime tests.
- For this subset, the relevant build toggles are explicitly present and named consistently with the corresponding source files.
