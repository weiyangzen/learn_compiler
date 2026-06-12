# Research: sources/linux/drivers/mfd/rohm-bd9576.c

## Purpose
This file is the MFD core for ROHM BD9576MUF and BD9573MUF PMICs. It creates regulator and watchdog child devices, and for BD9576 only, optionally exposes interrupt resources for regulator fault notifications.

## Important APIs/Data Structures
`bd957x_i2c_probe()` is the main entry point. `bd9573_mfd_cells` and `bd9576_mfd_cells` select child names. `bd957x_regmap` configures the 8-bit cached register map with volatile status ranges. `bd9576_irqs`, `bd9576_irq_chip`, and `bd9576_regulator_irqs` describe main interrupt bits and the subset passed to the regulator child.

## Control Flow
Probe selects BD9573 or BD9576 from OF match data, initializes the I2C regmap, then decides whether IRQs are usable. BD9576 uses IRQs only if `i2c->irq` is present; BD9573 never uses them because its supported interrupt behavior is fatal. If IRQs are usable, the driver attaches the regmap IRQ chip and gives regulator IRQ resources to the regulator cell. Otherwise it masks all main interrupts and registers children without an IRQ domain.

## Dependencies
The driver depends on I2C, regmap, MFD core, optional regmap-IRQ, OF match data, and `linux/mfd/rohm-bd957x.h`. It uses ROHM generic chip type IDs from `rohm-generic.h`.

## Integration Points
OF compatibles are `rohm,bd9576` and `rohm,bd9573`. Children are `bd9576-regulator` or `bd9573-regulator` plus `bd9576-wdt`. Regulator consumers may receive named IRQs `bd9576-temp`, `bd9576-ovd`, and `bd9576-uvd` only when a usable parent IRQ is configured.

## Risks
The file documents problematic BD9576 IRQ behavior: the IRQ line remains asserted while a hardware condition persists. Boards without IRQs lose notifier support by design. Because `bd9576_mfd_cells` is static and has resources assigned during probe, multiple instances could share mutated cell state.

## Test/Build Signals
Build the MFD driver with ROHM BD957x headers and child regulator/watchdog drivers. Runtime signals include successful masking when no IRQ is present, successful IRQ-domain creation when one is present, and child registration with or without regulator IRQ resources depending on board wiring.
