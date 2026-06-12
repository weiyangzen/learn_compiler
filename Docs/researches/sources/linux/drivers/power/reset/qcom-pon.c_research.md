# Research: sources/linux/drivers/power/reset/qcom-pon.c

## Purpose
Implements Qualcomm SPMI PMIC PON reboot-mode storage so reboot commands can request bootloader, recovery, or other modes.

## Important APIs/Data Structures
`struct qcom_pon` contains a regmap, reboot-mode driver, and register offset. Key functions are `qcom_pon_reboot_mode_write`, `qcom_pon_probe`, and the `qcom_pon_driver`.

## Control Flow
Probe gets the parent PMIC regmap and PON offset, initializes a `struct reboot_mode_driver`, and registers it with `devm_reboot_mode_register`. On reboot notification, the write callback stores the selected magic in the PON warm-reset reason register.

## Dependencies
Depends on Qualcomm architecture, SPMI PMIC MFD support, regmap, OF platform devices, and the reboot-mode core.

## Integration Points
Selected by `POWER_RESET_QCOM_PON`, which selects `REBOOT_MODE`. It integrates Linux reboot command strings with Qualcomm PMIC state consumed by boot ROM, firmware, or bootloader.

## Risks
Register offsets and mode magic values must match the PMIC binding. Regmap writes during reboot notification can fail late. Missing or malformed `mode-*` DT properties leave commands unmapped.

## Test/Build Signals
Build with `ARCH_QCOM` and `MFD_SPMI_PMIC`. Runtime tests should inspect `/sys/class/reboot-mode`, issue named reboot commands, and verify PON register magic values.
