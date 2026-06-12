# Research: sources/linux/drivers/usb/typec/ucsi/Kconfig

## Purpose
This file defines Kconfig options for the USB Type-C Connector System Software Interface core and its platform-specific transport drivers. It lets kernel configurations select the common UCSI core and choose ACPI, Cypress CCGx I2C, STM32G0 I2C, Qualcomm PMIC GLINK, ChromeOS EC, Lenovo Yoga C630, or Huawei Gaokun front-ends.

## Important APIs and Data Structures
The key symbols are `TYPEC_UCSI`, `UCSI_CCG`, `UCSI_ACPI`, `UCSI_STM32G0`, `UCSI_PMIC_GLINK`, `CROS_EC_UCSI`, `UCSI_LENOVO_YOGA_C630`, and `UCSI_HUAWEI_GAOKUN`. These symbols are consumed by the local Makefile to include core and transport objects.

`TYPEC_UCSI` is the common tristate. It depends on little-endian CPUs and has a permissive dependency expression for `USB_ROLE_SWITCH`, allowing builds whether the role-switch framework is enabled or not. It selects `USB_COMMON` when debugfs is enabled.

## Control Flow
Kconfig has configuration flow rather than runtime flow. Enabling `TYPEC_UCSI` opens the nested menu for transport drivers. Each transport option adds dependency checks that match its bus or platform provider, such as `ACPI`, `I2C`, `QCOM_PMIC_GLINK`, `MFD_CROS_EC_DEV`, or embedded controller drivers.

## Dependencies
The dependencies encode build prerequisites. ChromeOS EC UCSI requires `MFD_CROS_EC_DEV` and `CROS_USBPD_NOTIFY`; the Yoga and Huawei drivers depend on their EC drivers and optionally select `DRM_AUX_HPD_BRIDGE` when DRM bridge and OF support are present.

## Integration Points
The selected symbols map directly to object lists in `Makefile`. The help text documents module names such as `typec_ucsi`, `ucsi_acpi`, `ucsi_ccg`, and `cros_ec_ucsi`. Platform binding tables in the corresponding C files determine which configured driver probes on real hardware.

## Risks
Incorrect dependencies can produce drivers that compile but cannot link due to missing subsystem APIs, or can hide valid hardware support from users. The nested `if TYPEC_UCSI` means no transport can be selected without the core, so accidental disabling of the core disables all UCSI front-ends.

## Test and Build Signals
Build signals are visible through generated `.config` values and whether the expected modules are built. Runtime signals depend on the selected transport probing and registering a UCSI instance through `ucsi_create()` and `ucsi_register()`.
