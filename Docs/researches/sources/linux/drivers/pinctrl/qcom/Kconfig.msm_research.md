# Research: sources/linux/drivers/pinctrl/qcom/Kconfig.msm

## Purpose
This fragment lists Qualcomm MSM/TLMM SoC-specific pin controller driver options that are available when the common `PINCTRL_MSM` core is enabled. It provides one tristate per supported platform family and a KUnit test driver option.

## Important APIs and Data Structures
The file defines many `PINCTRL_*` symbols, including APQ, IPQ, MSM, MDM, QCM/QCS, QDU/QRU, SA/SAR, SC/SDM/SDX, SM, X1E80100, and `PINCTRL_TLMM_TEST`. Most options are simple tristates with architecture or firmware-interface dependencies and descriptive help text. `PINCTRL_TLMM_TEST` depends on `KUNIT`.

## Control Flow
Kconfig processes the options only inside `if PINCTRL_MSM`. Individual entries add architecture gates such as `ARM`, `ARM64`, `(OF || ACPI)`, `ACPI`, or `COMPILE_TEST`. User selection of a symbol controls whether the matching qcom TLMM driver object is built by the corresponding Makefile outside this file.

## Dependencies
The fragment depends on the common qcom Kconfig selecting shared pinctrl, pinmux, pinconf, gpiolib, and IRQ support. Individual entries add platform constraints; for example QDF2xxx depends on ACPI, several older SoCs depend on ARM, and most newer SoCs depend on ARM64 or compile-test.

## Integration Points
Each symbol is intended to pair with a concrete qcom pinctrl driver source and compatible table. The common `PINCTRL_MSM` core supplies shared TLMM behavior, while these symbols gate platform-specific data tables and probe drivers. The test symbol integrates with KUnit for TLMM interrupt testing.

## Risks
The long list is easy to desynchronize from Makefile entries, driver filenames, or Device Tree compatible support. Some help text and indentation are inconsistent, which is harmless for behavior but can make review harder. Missing architecture dependencies could expose drivers to unsupported build combinations; overly strict dependencies could block useful compile-test coverage.

## Test and Build Signals
Build validation should enable representative ARM, ARM64, ACPI, OF, and `COMPILE_TEST` combinations, plus `PINCTRL_TLMM_TEST` with KUnit. A useful audit is comparing every symbol here with the qcom pinctrl Makefile and driver source list.
