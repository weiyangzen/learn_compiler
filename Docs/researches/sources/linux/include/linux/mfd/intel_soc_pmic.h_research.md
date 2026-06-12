# Research: sources/linux/include/linux/mfd/intel_soc_pmic.h

## Purpose
This header defines the generic Intel SoC PMIC parent data model and a helper for executing PMIC sequence elements used by Intel platform firmware flows.

## Important APIs/Data Structures
`enum intel_cht_wc_models` identifies Cherry Trail Whiskey Cove board/model quirks. `struct intel_soc_pmic` stores the parent IRQ, regmap, regmap IRQ chip data for the PMIC and chained blocks, device pointer, SCU IPC pointer, and model ID. The exported API `intel_soc_pmic_exec_mipi_pmic_seq_element` applies a register/mask/value sequence element to a PMIC I2C address.

## Control Flow
The parent PMIC driver initializes the regmap and top-level/chained IRQ chips. Child drivers use the shared parent state for register and IRQ access. Firmware sequence users call the MIPI PMIC helper to update PMIC registers as part of platform power/display sequences.

## Dependencies
It depends on Linux regmap and forward-declared device/SCU IPC types. Chained IRQ chip data comes from regmap-irq infrastructure.

## Integration Points
Intel PMIC MFD cores and child drivers for power button, thermal, ADC, charger, BCU, and critical events share this state. Board/model quirks use `cht_wc_model` to handle platform-specific behavior.

## Risks
Multiple chained IRQ domains must remain aligned with hardware interrupt blocks. Firmware-driven sequence writes can affect power rails, so masks must be correct. Board quirk detection errors can apply the wrong PMIC behavior to similar Cherry Trail devices.

## Test/Build Signals
Build signal is compilation of Intel SoC PMIC core and children. Runtime signals include successful regmap and IRQ-domain setup, correct child interrupt delivery, sequence-helper register updates, and expected behavior on known Cherry Trail Whiskey Cove models.
