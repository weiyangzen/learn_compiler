# Research: sources/linux/drivers/mfd/retu-mfd.c

## Purpose

This file is the Nokia Retu/Tahvo MFD core. It implements a custom 16-bit SMBus regmap, exports serialized register read/write helpers, registers variant-specific regmap IRQ chips and child devices, and optionally provides Retu-based system power-off.

## Important APIs/Data Structures

- `struct retu_dev` stores regmap, device, mutex, and regmap IRQ data.
- `retu_devs[]` registers Retu watchdog and power-button children; `tahvo_devs[]` registers a Tahvo USB child.
- `retu_irq_chip` and `tahvo_irq_chip` describe one-register IRQ controllers with different mask registers.
- `retu_read()` and `retu_write()` are exported serialized register access helpers.
- `retu_data[]` selects chip name, companion name, IRQ chip, and children based on I2C address.

## Control Flow

- `retu_probe()` uses I2C address 1 or 2 to select Retu or Tahvo data, allocates state, initializes mutex and custom regmap bus, reads ASIC revision, masks all interrupts, registers the regmap IRQ chip, and adds child devices with the IRQ base from regmap-irq.
- If the device is Retu at address 1 and no global `pm_power_off` exists, probe installs `retu_power_off()`.
- `retu_power_off()` sets the ignore-power-button bit, expires the watchdog immediately, and spins waiting for power loss.
- Removal clears the power-off hook if owned, removes MFD children, and unregisters the regmap IRQ chip.

## Dependencies

- Depends on I2C SMBus word transactions, regmap custom bus callbacks, regmap-irq, MFD core, mutexes, and Retu register definitions from `<linux/mfd/retu.h>`.
- Supports I2C IDs and OF compatibles for `nokia,retu` and `nokia,tahvo`.
- Child drivers may call the exported Retu register helpers.

## Integration Points

- Retu power-button child receives IRQ resource `RETU_INT_PWR`; Tahvo USB child receives `TAHVO_INT_VBUS`.
- `mfd_add_devices()` receives the regmap IRQ base so child IRQ resources map to Linux IRQ numbers.
- System power-off uses the Retu watchdog path and is installed only for the Retu address.
- The custom regmap bus hides 8-bit register and 16-bit value SMBus formatting from children.

## Risks

- `retu_probe()` indexes by I2C address and only checks `i2c->addr > ARRAY_SIZE(retu_data)`, so address zero would underflow if ever used.
- `retu_power_off()` intentionally never returns after watchdog expiry; failures before power loss would hang in the loop.
- The custom regmap callbacks use `BUG_ON()` for size mismatches, making incorrect regmap configuration fatal.
- `regmap_add_irq_chip()` is non-devm, so removal and probe failure paths must delete it explicitly.

## Test/Build Signals

- Build signal: exported `retu_read()` and `retu_write()` must link for Retu/Tahvo child drivers.
- Probe signal: revision log should identify Retu/Tahvo and optional Vilma/Betty companion.
- IRQ signal: power-button or VBUS events should route through the regmap IRQ base to child devices.
- Poweroff signal: Retu systems should set `pm_power_off` when no other handler exists.
