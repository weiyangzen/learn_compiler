# Research: sources/linux/drivers/mfd/da9150-core.c

## Purpose
This file is the MFD core and I2C driver for the Dialog DA9150 charger/PMIC. It provides main regmap access, raw QIF I2C access helpers, exported register helper APIs, regmap IRQ setup, MFD child registration, and shutdown handling.

## Important APIs/Data Structures
- `da9150_regmap_config` defines paged 8-bit register access with 16-bit logical register addresses and volatile register policy.
- Exported helpers include `da9150_read_qif()`, `da9150_write_qif()`, `da9150_reg_read()`, `da9150_reg_write()`, `da9150_set_bits()`, `da9150_bulk_read()`, and `da9150_bulk_write()`.
- `da9150_irqs` and `da9150_regmap_irq_chip` map charger, GPADC, fuel-gauge, and fault events.
- `da9150_devs` registers GPADC, charger, and fuel gauge MFD cells with IRQ resources.

## Control Flow
Probe allocates `struct da9150`, creates the primary I2C regmap, reads the QIF base address, creates a dummy I2C client for the QIF address, applies platform fuel-gauge pdata if present, registers a regmap IRQ chip, enables IRQ wake, and adds MFD children. Remove deletes the IRQ chip, removes children, and unregisters the QIF client. Shutdown enables wakeup and requests disabled mode through register updates.

## Dependencies
- I2C, regmap, regmap-irq, MFD core, interrupt, and DA9150 core/register headers.
- Child drivers for `da9150-gpadc`, `da9150-charger`, and `da9150-fuel-gauge`.

## Integration Points
- Child drivers can use exported helper APIs for normal and QIF register access.
- Device tree compatible `dlg,da9150` and I2C ID `da9150` bind this core.
- Platform data can provide an IRQ base and fuel-gauge child pdata.

## Risks
- Raw QIF reads require STOP/START rather than repeated start; replacing them with normal SMBus-style transactions would break QIF access.
- Exported helper reads return `u8` even after logging errors, so callers need their own validity context.
- Shutdown writes power-state bits unconditionally, making suspend/poweroff behavior hardware-sensitive.

## Test/Build Signals
- Build signal is the registered I2C driver and exported DA9150 helper symbols.
- Runtime probe should create the QIF dummy client, regmap IRQ chip, and three child devices.
- Charger insertion, GPADC conversion, fuel-gauge IRQ, and system shutdown are key behavioral signals.
