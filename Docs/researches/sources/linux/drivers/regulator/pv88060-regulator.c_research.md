# Research: sources/linux/drivers/regulator/pv88060-regulator.c

## Purpose
This I2C driver registers the Powerventure PV88060 regulators: one buck, seven LDOs, and load switches. It supports voltage and current configuration where available, buck mode control, and optional IRQ forwarding for VDD fault and over-temperature events.

## Important APIs/Data Structures
`struct pv88060_regulator` embeds `struct regulator_desc` and a buck configuration register used for mode operations. `struct pv88060` stores device, regmap, and registered regulator devices. The descriptor table is generated with `PV88060_BUCK`, `PV88060_LDO`, and `PV88060_SW` macros. Buck ops add mode and current-limit operations; LDO ops provide voltage selection; switch ops only expose enable state.

## Control Flow
`pv88060_i2c_probe()` allocates driver data, initializes regmap, optionally masks interrupts and requests a threaded IRQ, unmasks VDD fault and over-temperature interrupts, then registers regulators from `pv88060_regulator_info[]`. `pv88060_irq_handler()` reads EVENT_A, sends under-voltage or over-temperature notifier events to all registered regulators, and clears handled event bits. Buck mode getters/setters translate register mode bits into regulator framework modes.

## Dependencies
The file depends on I2C, regmap, interrupt handling, regulator core, optional OF matching, and the local `pv88060-regulator.h` register definitions. It can consume legacy platform regulator init data through `dev_get_platdata()`.

## Integration Points
The I2C ID is `pv88060`; the OF compatible is `pvs,pv88060`. Child regulator nodes are expected under `regulators` with names matching the descriptor macros. IRQ presence is optional, but without an IRQ the driver only logs a warning and skips fault notifications.

## Risks
`PV88060_MAX_REGULATORS` is 14 but `pv88060_regulator_info[]` contains 15 entries, including a duplicate `SW4`; the probe loop registers only the first 14 and likely skips `SW6`. The rdev array is sized for 14, so the descriptor table/count mismatch is a maintenance hazard. IRQ faults are broadcast to all regulators rather than the affected rail. Platform init data indexing assumes it matches the descriptor order.

## Test/Build Signals
Build with I2C, REGMAP, REGULATOR, and optional OF/IRQ support. Runtime checks should confirm the number and names of registered regulators, buck voltage/current/mode operations, LDO voltage selection, switch enable/disable, IRQ masking/unmasking, and notifier delivery for EVENT_A fault bits.
