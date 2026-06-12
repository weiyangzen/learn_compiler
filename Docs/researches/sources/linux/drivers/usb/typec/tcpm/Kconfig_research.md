# Research: sources/linux/drivers/usb/typec/tcpm/Kconfig

## Purpose
This Kconfig file defines configuration entries for the USB Type-C Port Controller Manager and related TCPC drivers.

## Important APIs/Data Structures
- `TYPEC_TCPM` enables the TCPM state machine and selects `USB_ROLE_SWITCH` and `POWER_SUPPLY`.
- `TYPEC_TCPCI` enables the generic TCPCI driver and selects `REGMAP_I2C`.
- Child entries cover RT1711H, MT6360, MT6370, Maxim TCPCI, Fairchild FUSB302, Intel Whiskey Cove, and Qualcomm PMIC Type-C drivers.

## Control Flow
Kconfig control flow is hierarchical: vendor TCPCI options are nested under `TYPEC_TCPCI`, while FUSB302, WCOVE, and Qualcomm PMIC are direct children of `TYPEC_TCPM`. The final `endif` closes the TCPM menu.

## Dependencies
Dependencies include `USB`, `I2C`, MFD symbols for some vendor chips, `ACPI` for WCOVE, Qualcomm architecture or compile testing for Qualcomm PMIC, and optional DRM bridge integration for FUSB302 and Qualcomm PMIC.

## Integration Points
Selections in this file drive which objects are built by the sibling Makefiles. The `DRM_AUX_HPD_BRIDGE` selections connect Type-C controller drivers with DisplayPort HPD bridge support when DRM bridge and OF support are available.

## Risks
Incorrect dependency expressions can expose drivers without required framework support or hide buildable drivers. The Maxim option is nested under generic TCPCI, matching its Makefile composition, while the Qualcomm PMIC option builds a subdirectory module and should remain under TCPM.

## Test/Build Signals
Build signals are menuconfig visibility and successful allmodconfig/allyesconfig coverage for each symbol. Dependency tests should confirm `TYPEC_FUSB302` and `TYPEC_QCOM_PMIC` select the HPD bridge only under the intended DRM/OF conditions.
