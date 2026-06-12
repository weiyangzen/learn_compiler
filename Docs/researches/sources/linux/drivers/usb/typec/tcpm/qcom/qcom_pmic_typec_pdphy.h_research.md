# Research: sources/linux/drivers/usb/typec/tcpm/qcom/qcom_pmic_typec_pdphy.h

## Purpose
This header declares Qualcomm PMIC PD PHY resource descriptors and probe APIs for the real and stub PD PHY implementations.

## Important APIs/Data Structures
- `PMIC_PDPHY_MAX_IRQS` bounds the IRQ descriptor array.
- `struct pmic_typec_pdphy_irq_params` maps a virtual IRQ ID to a firmware IRQ name.
- `struct pmic_typec_pdphy_resources` groups the IRQ array and active count.
- `pm8150b_pdphy_res` is the exported resource table for PM8150B.
- `qcom_pmic_typec_pdphy_probe()` and `qcom_pmic_typec_pdphy_stub_probe()` install PD PHY callbacks into the shared aggregate driver.

## Control Flow
There is no runtime control flow here. The top-level driver selects either the real PD PHY probe or the stub probe based on matched resource data.

## Dependencies
It includes platform device and regmap headers and depends on the shared `struct pmic_typec` declaration from `qcom_pmic_typec.h` being visible to includers.

## Integration Points
The top-level Qualcomm PMIC Type-C driver uses this header to call the correct PD PHY setup path. The real implementation uses the resource table to request named IRQs.

## Risks
Resource tables must keep `nr_irqs` consistent with populated `irq_params`. Virtual IRQ IDs must match the switch cases in the PD PHY ISR. The comment guard name differs from the actual macro name at the final `#endif`, which is harmless but can confuse maintenance.

## Test/Build Signals
Compilation of both real and stub PD PHY files validates the API. Runtime probe should fail cleanly when required named IRQs are absent and should accept resource counts up to `PMIC_PDPHY_MAX_IRQS`.
