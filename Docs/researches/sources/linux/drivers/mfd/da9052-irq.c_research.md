# Research: sources/linux/drivers/mfd/da9052-irq.c

## Purpose
This file implements interrupt support for DA9052 PMICs using `regmap-irq`. It maps the four DA9052 event/mask registers into Linux virtual IRQs, exports convenience wrappers for child drivers, and wires the auxiliary ADC interrupt to the core completion used by manual conversions.

## Important APIs/Data Structures
- `da9052_irqs` maps `DA9052_IRQ_*` identifiers to event register offsets and bit masks.
- `da9052_regmap_irq_chip` describes status, mask, and ack bases for the four event registers.
- Exported helpers include `da9052_enable_irq()`, `da9052_disable_irq()`, `da9052_disable_irq_nosync()`, `da9052_request_irq()`, and `da9052_free_irq()`.
- `da9052_irq_init()` and `da9052_irq_exit()` are called by the DA9052 core.

## Control Flow
Initialization calls `regmap_add_irq_chip()` for the PMIC parent IRQ, then requests the `DA9052_IRQ_ADC_EOM` virtual IRQ for `da9052_auxadc_irq()`. When ADC conversion completes, the handler completes `da9052->done`. Exported helpers translate logical DA9052 IRQ numbers through `regmap_irq_get_virq()` before calling standard IRQ APIs.

## Dependencies
- Regmap IRQ core, Linux IRQ APIs, and DA9052 register/IRQ definitions.
- Shared `struct da9052` fields: `regmap`, `chip_irq`, `irq_data`, `dev`, and `done`.
- DA9052 child drivers that request logical PMIC IRQs through these wrappers.

## Integration Points
- `da9052-core.c` depends on this file to provide PMIC interrupt domains before child MFD devices are added.
- `da9052_adc_manual_read()` relies on `DA9052_IRQ_ADC_EOM` being requested here.
- Child drivers receive IRQ resources or call exported helpers to manage PMIC interrupts.

## Risks
- Parent IRQ flags are hard-coded as low-triggered oneshot; mismatched board wiring can prevent delivery.
- The ADC IRQ request is part of core initialization, so failure prevents the whole MFD from probing.
- Logical IRQ numbers must stay aligned with header definitions and `da9052_irqs` indices.

## Test/Build Signals
- Build requires exported helper prototypes to match DA9052 headers.
- Runtime probe should not log `regmap_add_irq_chip failed` or ADC IRQ request failures.
- Manual ADC reads and child interrupt handlers are the main behavioral tests.
