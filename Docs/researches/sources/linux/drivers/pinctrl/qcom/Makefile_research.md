# Research: sources/linux/drivers/pinctrl/qcom/Makefile

## Purpose
This Makefile is the build map for Qualcomm pin control drivers. It connects Kconfig symbols to the object files that implement each SoC-specific TLMM, PMIC, SSBI, LPASS LPI, and test pinctrl driver in this directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_PINCTRL_MSM) += pinctrl-msm.o` builds the shared Qualcomm MSM pinctrl core used by the SoC table drivers.
- Per-SoC `obj-$(CONFIG_PINCTRL_...) += pinctrl-...o` entries build individual TLMM data drivers such as APQ8064, APQ8084, Eliza, Glymur, Hawi, and IPQ4019.
- Shared family symbols select reusable drivers: `CONFIG_PINCTRL_QCOM_SPMI_PMIC`, `CONFIG_PINCTRL_QCOM_SSBI_PMIC`, `CONFIG_PINCTRL_LPASS_LPI`, and `CONFIG_PINCTRL_TLMM_TEST`.

## Control Flow
There is no runtime control flow in this file. During kernel build, Kbuild evaluates each `obj-$(CONFIG_...)` expression after configuration and includes the corresponding object when the symbol is enabled as built-in or module.

## Dependencies
- Depends on Kbuild interpreting `obj-y` and `obj-m` style variables.
- Depends on matching Kconfig symbols being declared elsewhere in the Qualcomm pinctrl Kconfig files.
- Depends on source/object names remaining aligned, because entries such as `pinctrl-eliza.o` expect a corresponding `pinctrl-eliza.c`.

## Integration Points
- Integrates the directory with the wider kernel build graph through the parent pinctrl Makefile.
- Integrates SoC-specific table drivers with the common `pinctrl-msm.o` core when their Kconfig symbols are enabled.
- The listed work-item drivers are all wired here: `CONFIG_PINCTRL_APQ8064`, `CONFIG_PINCTRL_APQ8084`, `CONFIG_PINCTRL_ELIZA`, `CONFIG_PINCTRL_GLYMUR`, `CONFIG_PINCTRL_HAWI`, and `CONFIG_PINCTRL_IPQ4019`.

## Risks
- A missing or misspelled object entry makes a configured driver silently absent from the build.
- A stale Kconfig symbol or object filename breaks only the affected configuration, so coverage requires building the relevant config combinations.
- Multiple drivers depend on the common `pinctrl-msm.o`; disabling or misconfiguring `CONFIG_PINCTRL_MSM` can break otherwise correct SoC entries.

## Test/Build Signals
- Build signal: enabling each listed `CONFIG_PINCTRL_*` symbol should produce the matching `.o` target without "No rule to make target" or unresolved-symbol errors.
- Integration signal: built kernels or modules should include only the object files selected by the active configuration.
- Regression signal: `make drivers/pinctrl/qcom/` or a Qualcomm defconfig build exposes syntax errors in this Makefile and missing source/object mappings.
