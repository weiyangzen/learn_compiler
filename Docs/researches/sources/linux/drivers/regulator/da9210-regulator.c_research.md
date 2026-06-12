# Research: sources/linux/drivers/regulator/da9210-regulator.c

## Purpose

`da9210-regulator.c` is an I2C regulator driver for the Dialog DA9210 buck regulator. It exposes one voltage regulator with linear voltage selection, current-limit table support, optional IRQ-driven fault notifications, and DT/platform-data constraints.

## Important APIs and Data Structures

- `struct da9210` stores the registered `regulator_dev` and regmap.
- `da9210_regmap_config` configures simple 8-bit register and value access.
- `da9210_buck_ops` uses generic regmap helpers for enable, voltage selector, voltage listing, and current limit.
- `da9210_buck_limits[]` lists current-limit selectors from 1.6 A to 4.6 A.
- `da9210_reg` is the single `regulator_desc` with voltage range 300 mV to 1570 mV in 10 mV steps.
- `da9210_irq_handler()` maps DA9210 event bits to regulator notifier events.

## Control Flow

Probe allocates driver state, initializes I2C regmap, fills `regulator_config` from platform data or OF init data, masks all interrupt sources to deassert the IRQ line, registers the DA9210 regulator, and, if an IRQ is present, requests a threaded IRQ and unmasks the event bits handled by the driver.

The IRQ handler reads `DA9210_REG_EVENT_B`, sends notifications for over-current, not-power-good/under-voltage, over-temperature, and VMAX/regulation-out events, writes handled bits back to clear them, and returns `IRQ_HANDLED` only when a known bit was handled.

## Dependencies

- I2C, regmap, regulator framework, regulator machine constraints, and OF regulator helpers.
- Private register definitions in `da9210-regulator.h`.
- Optional low-triggered shared IRQ from the I2C device.

## Integration Points

- I2C driver name and ID `da9210`; OF compatible `dlg,da9210`.
- Registers a regulator named `DA9210` with supply and constraints resolved through regulator core.
- Sends regulator notifier events to consumers registered on the DA9210 `rdev`.

## Risks

- The regmap config has no range paging, even though the header defines registers above 0xff; this driver only accesses simple addresses in its active paths.
- No IRQ is tolerated with a warning, so fault notifications may be absent on some boards.
- IRQ setup masks all interrupts first, then unmasks selected `EVENT_B` sources; board-specific GPIO events are intentionally ignored.
- Current-limit selector table and mask must stay consistent with `DA9210_REG_BUCK_ILIM`.

## Test and Build Signals

- Build with I2C, regmap, regulator, OF, and interrupt support.
- Probe tests should cover platform-data and OF constraint paths, with and without IRQ.
- Regulator tests should cover enable, voltage selector bounds, current-limit table selection, and current readback.
- IRQ tests should inject each handled `EVENT_B` bit and verify notification and event clear writes.
