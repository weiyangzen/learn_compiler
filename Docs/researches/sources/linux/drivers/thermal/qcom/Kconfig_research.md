# Research: sources/linux/drivers/thermal/qcom/Kconfig

## Purpose
`qcom/Kconfig` declares Qualcomm thermal driver options for TSENS, SPMI ADC thermal monitor, SPMI temperature alarm, and Limits Management Hardware.

## Important APIs and Data Structures
The file defines `CONFIG_QCOM_TSENS`, `CONFIG_QCOM_SPMI_ADC_TM5`, `CONFIG_QCOM_SPMI_TEMP_ALARM`, and `CONFIG_QCOM_LMH`. These symbols control the objects listed in `qcom/Makefile`.

## Control Flow
Kconfig makes TSENS depend on QFPROM NVMEM plus `ARCH_QCOM` or compile testing. The SPMI PMIC drivers require OF, SPMI, and IIO, and select `REGMAP_SPMI`. ADC-TM5 also selects `QCOM_VADC_COMMON`. LMH depends on Qualcomm architecture or compile testing and selects `QCOM_SCM`.

## Dependencies
The options connect to NVMEM, SPMI, IIO, regmap, Qualcomm ADC common code, Qualcomm SCM firmware calls, and architecture selection.

## Integration Points
The top-level thermal Kconfig includes this submenu. Selected symbols build the local TSENS composite object, PMIC thermal monitor modules, PMIC alarm module, and LMH platform driver.

## Risks
Kconfig dependencies are part of runtime correctness: TSENS needs calibration NVMEM, PMIC drivers need parent SPMI regmaps and IIO channels, and LMH needs SCM firmware. Enabling compile-test can cover syntax without guaranteeing runtime dependencies or firmware behavior.

## Test and Build Signals
Build signals include visibility of each symbol under the expected dependency set and object selection in `qcom/Makefile`. Useful matrix entries are TSENS with QFPROM, SPMI ADC-TM5 with IIO, SPMI temp alarm with IIO optional ADC, and LMH with SCM enabled.
