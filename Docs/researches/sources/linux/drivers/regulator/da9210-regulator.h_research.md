# Research: sources/linux/drivers/regulator/da9210-regulator.h

## Purpose

`da9210-regulator.h` defines private platform data, register addresses, and bit masks for the DA9210 buck regulator driver.

## Important APIs and Data Structures

- `struct da9210_pdata` carries `struct regulator_init_data da9210_constraints` for non-DT users.
- Register macros cover page selection, status/event/mask/control, GPIO, buck control/current/voltage, I2C interface, OTP, and configuration registers.
- Event and mask bits identify GPIO, over-current, not-power-good, temperature warning/critical, and VMAX events.
- Buck-control masks define enable, GPIO control, power-down disable, voltage selector bank, DVC control, current limit, mode, slew/startup/power-down controls, and VBUCK selector fields.

## Control Flow

This header has no executable control flow. Its definitions are consumed by `da9210-regulator.c` to build the regulator descriptor, program interrupt masks, handle events, and access buck voltage/current registers.

## Dependencies

- Included by the DA9210 C driver.
- References `struct regulator_init_data`, so includers need regulator machine definitions before using the platform-data struct.

## Integration Points

- Provides the register and mask constants for the single DA9210 buck descriptor.
- Provides event names used by the IRQ handler for regulator notifier mapping.
- Provides platform-data shape for board files that do not use device tree.

## Risks

- The file defines many registers that the C driver does not actively use; future additions need paging/regmap behavior checked for addresses above 0xff.
- Some GPIO definitions appear copied from adjacent register layouts and should be verified against the datasheet before use.
- Platform data is minimal and only carries constraints; board-specific GPIO or mode setup is not represented here.

## Test and Build Signals

- Compile validation comes through `da9210-regulator.c`.
- Register/mask correctness should be tested by regmap traces for voltage, current limit, IRQ mask, and event clear operations.
- Board-file users should compile-test `struct da9210_pdata` initialization.
