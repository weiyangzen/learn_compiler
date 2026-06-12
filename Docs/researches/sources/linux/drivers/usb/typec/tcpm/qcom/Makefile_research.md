# Research: sources/linux/drivers/usb/typec/tcpm/qcom/Makefile

## Purpose
This Makefile builds the Qualcomm PMIC TCPM module from its shared manager, Type-C port, PD PHY, and PD PHY stub components.

## Important APIs/Data Structures
- `obj-$(CONFIG_TYPEC_QCOM_PMIC) += qcom_pmic_tcpm.o` defines the module object.
- `qcom_pmic_tcpm-y` includes `qcom_pmic_typec.o`, `qcom_pmic_typec_port.o`, `qcom_pmic_typec_pdphy.o`, and `qcom_pmic_typec_pdphy_stub.o`.

## Control Flow
Kbuild links all listed component objects into one module whenever `TYPEC_QCOM_PMIC` is enabled. The stub is always included so PMIC variants without a PD PHY can still populate TCPM PD callbacks.

## Dependencies
It depends on the `TYPEC_QCOM_PMIC` Kconfig symbol and the sibling C files in this subdirectory.

## Integration Points
This module is reached from the parent `tcpm/Makefile` through `obj-$(CONFIG_TYPEC_QCOM_PMIC) += qcom/`.

## Risks
Removing the stub object would break PMI632-like variants that lack a PD PHY. Omitting either the port or PD PHY object would leave `qcom_pmic_typec.o` with unresolved probe helpers.

## Test/Build Signals
Build should produce the `qcom_pmic_tcpm` module with all four objects linked. A compile test with `CONFIG_TYPEC_QCOM_PMIC=m` is the direct signal.
