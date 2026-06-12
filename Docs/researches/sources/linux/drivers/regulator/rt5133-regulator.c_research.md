# Research: sources/linux/drivers/regulator/rt5133-regulator.c

## Purpose
This file implements an I2C regulator driver for Richtek RT5133 and RT5133A multi-LDO devices. It registers a base regulator plus eight LDOs, exposes three GPIO outputs, validates vendor ID, performs a software reset, uses CRC8-protected I2C transfers through a custom regmap bus, and reports regulator fault events through an IRQ handler.

## Important APIs/Data Structures
- `struct rt5133_priv` stores regmap, optional hardware enable GPIO, regulator devices, GPIO chip, variant data, cached GPIO state, and CRC8 tables.
- `struct chip_data` selects either `rt5133_regulators` or `rt5133a_regulators` based on vendor bits.
- `rt5133_regmap_bus` supplies custom `.read` and `.write` methods that append/check CRC8 bytes.
- `rt5133_intr_handler()` maps LDO over-current and power-good-bad events to regulator notifier calls.
- `RT5133_REGULATOR_DESC()` builds LDO descriptors with voltage tables, enable bits, selector bits, active discharge, and supply names.

## Control Flow
Probe allocates private state, populates CRC8 tables, optionally requests `enable` GPIO high, initializes the custom regmap, validates the vendor information, issues a software reset, registers the base regulator and eight LDOs, applies DT shutdown-all policy bits, registers a GPIO chip, enables interrupts, and stores client data. Interrupt setup clears all events, unmasks all events, and requests a threaded IRQ. GPIO operations update `RT5133_REG_GPIO_CTRL` and keep `gpio_output_flag` synchronized for reads.

## Dependencies
The driver depends on I2C SMBus block transfers, CRC8 helpers, regmap custom bus support, GPIO chip APIs, interrupt support, OF regulator matching, and the regulator framework.

## Integration Points
The compatible is `richtek,rt5133`; vendor bits choose the exact RT5133/RT5133A descriptor table. Regulator nodes match `base` and `ldo1` through `ldo8` under `regulators`. Optional DT properties `richtek,oc-shutdown-all` and `richtek,pgb-shutdown-all` configure global LDO shutdown behavior.

## Risks
Probe always calls IRQ setup with `i2c->irq`; if no IRQ is configured, request failure may prevent use. Software reset occurs after vendor validation and before registration, so any bootloader LDO state may be reset. The custom CRC regmap limits raw read/write size to one data byte. Optional enable GPIO errors are logged but not returned, so a failed GPIO request can be tolerated unexpectedly.

## Test/Build Signals
Build with CRC8, I2C, GPIO, IRQ, regmap, and regulator support. Runtime validation should cover CRC read/write failures, vendor table selection, reset timing, all nine regulator registrations, GPIO output behavior, global shutdown DT properties, and IRQ notifier delivery for LDO OC/PGB events.
