# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_port.h

## Purpose
This header declares Qualcomm PMIC Type-C port resource descriptors and the port probe API.

## Important APIs/Data Structures
- `PMIC_TYPEC_MAX_IRQS` bounds the port IRQ descriptor array.
- `struct pmic_typec_port_irq_params` maps a virtual IRQ ID to a firmware IRQ name.
- `struct pmic_typec_port_resources` groups IRQ params and count.
- `pm8150b_port_res` is the exported PM8150B port resource table.
- `qcom_pmic_typec_port_probe()` installs port callbacks into the shared `struct pmic_typec`.

## Control Flow
There is no executable control flow in this header. The top-level Qualcomm PMIC Type-C probe calls the declared probe helper with the matched resource table and base address.

## Dependencies
It includes platform device and TCPM headers. The function declaration also relies on `struct pmic_typec` and `struct regmap` declarations being available through includers.

## Integration Points
This is the API boundary between `qcom_pmic_typec.c` and `qcom_pmic_typec_port.c`. Resource data here determines which firmware IRQ names the port implementation will request.

## Risks
Resource tables must keep `nr_irqs` consistent with initialized entries and with the ISR's virtual IRQ switch logic. The final include-guard comment differs from the macro spelling, which is harmless but may confuse reviewers.

## Test/Build Signals
Compilation of the Qualcomm PMIC Type-C module validates the declarations. Runtime probe should fail cleanly when required named IRQs are missing and should reject `nr_irqs` values above `PMIC_TYPEC_MAX_IRQS`.
