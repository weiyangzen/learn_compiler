# Research: sources/linux/drivers/pinctrl/qcom/Kconfig

## Purpose
This Kconfig fragment defines the Qualcomm pinctrl menu for the parent pinctrl hierarchy. It gates Qualcomm pinctrl choices, defines the common MSM TLMM core option, sources SoC-specific TLMM options, and declares PMIC and LPASS LPI pinctrl options.

## Important APIs and Data Structures
Key symbols are `PINCTRL_MSM`, `PINCTRL_QCOM_SPMI_PMIC`, `PINCTRL_QCOM_SSBI_PMIC`, `PINCTRL_LPASS_LPI`, and LPASS platform symbols such as `PINCTRL_SC7280_LPASS_LPI`, `PINCTRL_SM8250_LPASS_LPI`, and `PINCTRL_SM8650_LPASS_LPI`. `PINCTRL_MSM` selects pinmux, generic pinmux functions, pinconf, generic pinconf, gpiolib IRQ chip support, hierarchical IRQ domains, fast-EOI hierarchy handlers, and `QCOM_SCM`.

## Control Flow
Kconfig enters this block only for `ARCH_QCOM || COMPILE_TEST`. Enabling `PINCTRL_MSM` makes `Kconfig.msm` visible through a `source` directive. PMIC and LPASS options have their own dependency/select chains and can be enabled independently of individual TLMM SoC symbols where their dependencies are met.

## Dependencies
The core MSM option depends on `GPIOLIB` and `OF`; PMIC options depend on OF plus SPMI or SSBI-related infrastructure; LPASS options depend on `GPIOLIB`, `PINCTRL_LPASS_LPI`, and often `ARM64 || COMPILE_TEST`.

## Integration Points
This file connects user-visible Kconfig selections to qcom pinctrl drivers and to `qcom/Kconfig.msm`. It also selects shared subsystem capabilities that the driver implementations assume are present, such as pinmux, pinconf, gpiolib IRQ support, and hierarchical IRQ domains.

## Risks
Broad `select` usage can enable substantial IRQ and firmware infrastructure. The `PINCTRL_MSM` dependency on OF is specifically tied to generic pinconf DT parsing, so ACPI-only or test combinations need care. Platform LPASS symbols depend on the shared LPASS driver and will not build by themselves.

## Test and Build Signals
Kconfig/build validation should cover `ARCH_QCOM`, `COMPILE_TEST`, TLMM-only builds, PMIC SPMI/SSBI builds, and LPASS LPI platform selections. Expected signals are valid dependency resolution and no missing selected symbols.
