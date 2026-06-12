# Research: sources/linux/drivers/thermal/qcom/Makefile

## Purpose
`qcom/Makefile` defines the build composition for Qualcomm thermal drivers.

## Important APIs and Data Structures
`obj-$(CONFIG_QCOM_TSENS) += qcom_tsens.o` creates a composite TSENS object from `tsens.o`, `tsens-v2.o`, `tsens-v1.o`, `tsens-v0_1.o`, and `tsens-8960.o`. Separate object rules build `qcom-spmi-adc-tm5.o`, `qcom-spmi-temp-alarm.o`, and `lmh.o`.

## Control Flow
Kbuild includes the composite TSENS pieces whenever `CONFIG_QCOM_TSENS` is enabled. The PMIC ADC monitor, PMIC temp alarm, and LMH drivers are built independently based on their own symbols.

## Dependencies
This file depends on the local Kconfig symbols and on the TSENS shared core source being available alongside the version-specific files.

## Integration Points
The composite TSENS object allows the shared TSENS core to reference platform data exported by the version files. The standalone objects register their own platform drivers.

## Risks
Adding TSENS platform data in a new version file requires updating the composite object list. Removing a version file from the composite can break OF match data in the shared core. Standalone object names must match their source files and Kconfig symbols.

## Test and Build Signals
With `CONFIG_QCOM_TSENS=y/m`, build output should include every `tsens*.o` component inside `qcom_tsens`. Enabling each PMIC or LMH symbol should compile its corresponding object. Link errors around `data_*` TSENS symbols indicate a composite list mismatch.
