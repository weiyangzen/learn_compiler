# Research: sources/linux/drivers/mfd/stpmic1.c

## Purpose

This file is the STPMIC1 PMIC MFD core driver. It creates a cached I2C regmap with access tables, configures a regmap IRQ chip, registers a system power-off handler, and populates child devices from Device Tree.

## Important APIs/Data Structures

- `stpmic1_readable_ranges`, `stpmic1_writeable_ranges`, and `stpmic1_volatile_ranges` define regmap access tables.
- `stpmic1_regmap_config` configures 8-bit registers/values and `REGCACHE_MAPLE`.
- `stpmic1_irqs[]` defines PMIC interrupt bits across four IRQ registers.
- `stpmic1_regmap_irq_chip` maps pending, mask, unmask, and ack registers.
- `stpmic1_power_off()` is the registered sys-off callback.
- `stpmic1_probe()`, suspend, and resume manage the parent device.

## Control Flow

Probe allocates `struct stpmic1`, initializes I2C regmap, obtains the main IRQ from OF, reads and logs the PMIC version, registers the regmap IRQ chip, registers the power-off handler, and populates child DT nodes. Power-off retries the software switch-off bit update before logging I2C access failure. Suspend disables the main IRQ, and resume synchronizes the regcache before re-enabling it.

## Dependencies

The file depends on I2C, regmap, regmap IRQ, OF IRQ lookup, OF platform population, sys-off handling, PM helpers, and STPMIC1 register definitions from `<linux/mfd/stpmic1.h>` and DT bindings.

## Integration Points

Child PMIC function drivers live under the DT node and share the parent regmap. Interrupt consumers receive nested IRQs from the regmap IRQ chip. The kernel power-off path can call back into this driver to request PMIC shutdown.

## Risks

The power-off handler reports errors but returns `NOTIFY_DONE`, so it cannot stop shutdown progression. It retries only twice for transient I2C failures. Resume depends on regcache sync succeeding before IRQ re-enable. Probe requires an OF IRQ and does not support non-DT platform data.

## Test/Build Signals

Build should validate all STPMIC1 register and IRQ macros. Runtime signals include PMIC version logging, successful regmap IRQ domain creation, child DT population, power-off bit writes, suspend/resume regcache sync, and interrupt delivery for all defined PMIC events.
