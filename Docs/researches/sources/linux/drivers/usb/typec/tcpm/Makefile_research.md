# Research: sources/linux/drivers/usb/typec/tcpm/Makefile

## Purpose
This Makefile maps TCPCM-related Kconfig symbols to built objects and composite modules.

## Important APIs/Data Structures
- `obj-$(CONFIG_TYPEC_TCPM) += tcpm.o` builds the TCPM core.
- `obj-$(CONFIG_TYPEC_FUSB302) += fusb302.o`, `obj-$(CONFIG_TYPEC_TCPCI) += tcpci.o`, and similar lines build chip drivers.
- `typec_wcove-y := wcove.o` defines the Whiskey Cove module composition.
- `tcpci_maxim-y += tcpci_maxim_core.o maxim_contaminant.o` composes the Maxim TCPCI module.
- `obj-$(CONFIG_TYPEC_QCOM_PMIC) += qcom/` descends into the Qualcomm PMIC subdirectory.

## Control Flow
Kbuild evaluates each `obj-*` assignment based on the selected Kconfig symbol. Composite `*-y` assignments add implementation objects to a single module.

## Dependencies
The file depends on Kconfig symbols declared in `tcpm/Kconfig` and on corresponding source files in this directory and the `qcom` subdirectory.

## Integration Points
It is included by the parent Type-C Makefile when building Linux USB Type-C components. The Maxim module integrates `maxim_contaminant.c` into the same module as the Maxim TCPCI core.

## Risks
Object names must match actual source/module expectations. Missing a composite object would silently omit functionality such as contaminant detection. The Qualcomm subdirectory only builds when `TYPEC_QCOM_PMIC` is selected.

## Test/Build Signals
Build signals are correct module names and linked objects for each selected symbol. `make M=drivers/usb/typec/tcpm` with relevant symbols enabled should compile all listed objects.
