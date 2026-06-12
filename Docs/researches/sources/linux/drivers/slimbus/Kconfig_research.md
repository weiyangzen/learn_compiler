# Research: sources/linux/drivers/slimbus/Kconfig

## Purpose
Declares configuration for the SLIMbus framework and the Qualcomm NGD controller driver.

## Important APIs/Data Structures
Symbols are `SLIMBUS` as a tristate menuconfig and `SLIM_QCOM_NGD_CTRL` as a tristate controller option.

## Control Flow
There is no runtime control flow. Kconfig exposes controller options only when `SLIMBUS` is enabled.

## Dependencies
The Qualcomm NGD controller depends on `HAS_IOMEM`, `DMA_ENGINE`, `NET`, Qualcomm remoteproc common support or compile-test without it, and `ARCH_QCOM` or compile-test. It selects Qualcomm QMI and PDR helpers.

## Integration Points
Selections drive `drivers/slimbus/Makefile`, building the SLIMbus framework and optional Qualcomm controller.

## Risks
Controller dependency expressions are specific and prevent unsupported builds; changing them can expose missing helper dependencies. The framework help text recommends disabling SLIMbus when unsure.

## Test/Build Signals
Build with `CONFIG_SLIMBUS=y/m`; separately enable `CONFIG_SLIM_QCOM_NGD_CTRL` on Qualcomm or compile-test configurations and verify selected helper dependencies are present.
