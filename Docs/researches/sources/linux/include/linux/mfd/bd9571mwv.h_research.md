# Research: sources/linux/include/linux/mfd/bd9571mwv.h

## Purpose
This header defines register, product-ID, bit-mask, and IRQ constants for ROHM BD9571MWV-M and BD9574MWF-M PMIC drivers.

## Important APIs/data structures
- Register constants cover vendor/product/revision IDs, I2C mode bits, backup mode control/status, AVS/DVFS voltage IDs, GPIO direction/data/interrupt registers, keep registers, protection/system error status, interrupt request/mask, BD9574-specific SSCG/reset controls, and access key.
- Product constants distinguish BD9571MWV and BD9574MWF under the shared naming prefix.
- Bit masks define backup keep-on rails and interrupt request sources.
- `enum bd9571mwv_irqs` assigns IRQ indices for mode pins, protection errors, GPIO, timer/backup hold, watchdog overflow, and backup trigger.

## Control flow
There are no functions. The core driver reads identity registers, configures regmap/IRQ handling, and child drivers use the constants for GPIO, regulator/DVFS, watchdog, and error/status handling.

## Dependencies
The header includes device and regmap headers and uses Linux bit helpers. It depends on regmap, regmap-irq, MFD children, and product-specific PMIC drivers.

## Integration points
MFD core identity checks use vendor/product constants. GPIO and IRQ child paths use GPIO/INT registers and IRQ enum values. Regulator or DVFS consumers use AVS/DVFS voltage ID registers and backup keep-on masks.

## Risks
BD9571 and BD9574 share many names but differ in some registers and semantics, such as the IRQ comment that `BD9571MWV_IRQ_128H_OF` maps to BKUP_HOLD on BD9574MWF. Product-aware branching is required. The access-key register suggests some writes may require unlock sequencing not represented by this header alone.

## Test/build signals
Compile BD9571MWV/BD9574MWF MFD and children. Runtime checks include vendor/product validation, IRQ mapping for all enum values, GPIO interrupt behavior, DVFS/AVS register writes, and backup/watchdog status handling on both product variants.
