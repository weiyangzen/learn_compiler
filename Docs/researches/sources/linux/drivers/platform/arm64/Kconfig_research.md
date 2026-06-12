# Research: sources/linux/drivers/platform/arm64/Kconfig

## Purpose
This Kconfig file defines an ARM64 platform-devices submenu for EC-like device drivers, primarily Qualcomm laptop/tablet embedded-controller support.

## Important APIs/Data Structures
`menuconfig ARM64_PLATFORM_DEVICES` gates the submenu and defaults to enabled on ARM64. The child tristate symbols are `EC_ACER_ASPIRE1`, `EC_HUAWEI_GAOKUN`, `EC_LENOVO_YOGA_C630`, and `EC_LENOVO_THINKPAD_T14S`. Each symbol declares bus/framework dependencies and selects helper subsystems where needed, such as `AUXILIARY_BUS`, `INPUT_SPARSEKMAP`, `LEDS_CLASS`, `NEW_LEDS`, and optional `SND_CTL_LED`.

## Control Flow
Kconfig first evaluates `ARM64_PLATFORM_DEVICES`. If disabled, all child EC options are skipped. Enabled child symbols are consumed by `drivers/platform/arm64/Makefile` to compile the corresponding driver object.

## Dependencies
The drivers depend on combinations of `ARCH_QCOM || COMPILE_TEST`, `I2C`, `INPUT`, `DRM`, `POWER_SUPPLY`, and `HWMON`. These dependencies mirror the kernel subsystems used by the C files.

## Integration Points
This file exposes the drivers researched in the same directory to kernel configuration. It is sourced by `drivers/platform/Kconfig` and paired with `drivers/platform/arm64/Makefile`.

## Risks
Missing dependencies can allow compile failures when a driver references a subsystem that is disabled. Overly strict dependencies can prevent useful `COMPILE_TEST` coverage. The Yoga and Gaokun drivers export symbols for auxiliary child drivers, so their Kconfig must stay aligned with those auxiliary consumers.

## Test/Build Signals
`allmodconfig`, `allyesconfig`, and targeted configs enabling each `EC_*` symbol are the main signals. The file itself has no runtime behavior; its correctness is measured by whether selected objects compile and link with their dependent subsystems.
