# Research: sources/linux/drivers/regulator/pv88080-regulator.h

## Purpose
This header defines PV88080 register addresses and masks for both AA and BA hardware variants. It supplies the register-map data used by `pv88080-regulator.c` to program buck, HVBUCK, interrupt, current-limit, and voltage-range fields.

## Important APIs/Data Structures
The file contains preprocessor constants for system event/mask registers, AA and BA regulator register addresses, event bits, buck enable and voltage masks, current-limit and mode masks, HVBUCK enable/vsel masks, and voltage range/gain bitfields. There are no C structs or functions in the header.

## Control Flow
The header has no runtime control flow. Its constants feed the AA/BA `pv88080_compatible_regmap` tables and the mode/range calculations in the C driver.

## Dependencies
The header has no direct includes and is guarded by `__PV88080_REGISTERS_H__`. Consumers must include it in kernel code that provides normal integer and macro context.

## Integration Points
`pv88080-regulator.c` uses the AA/BA register definitions to select per-compatible register layouts. The IRQ handler uses the event and mask constants, while regulator descriptors use enable, vsel, current-limit, and mode masks.

## Risks
The header relies on the C driver to pair each AA/BA address with the correct compatible data. Any mismatch in address constants affects regulator programming silently because there is no chip ID validation in this file pair. Some comments mention BUCK2/BUCK3 for range fields even though the driver also reads corresponding fields for BUCK1 through its register-map table.

## Test/Build Signals
Build validation is successful compilation of `pv88080-regulator.c` for both OF and I2C ID paths. Runtime validation comes indirectly from correct regulator behavior on AA and BA devices, especially BUCK voltage range/gain decoding and interrupt mask/event handling.
