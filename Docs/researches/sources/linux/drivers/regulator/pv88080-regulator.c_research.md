# Research: sources/linux/drivers/regulator/pv88080-regulator.c

## Purpose
This I2C driver registers Powerventure PV88080 buck regulators for AA and BA register-map variants. It exposes three buck regulators plus one HVBUCK, supports dynamic voltage-range calculation from hardware configuration registers, and forwards VDD fault and over-temperature IRQs.

## Important APIs/Data Structures
`struct pv88080_regulator` embeds a regulator descriptor plus mode and voltage-range configuration registers. `struct pv88080_compatible_regmap` maps buck/HVBUCK register addresses and masks for AA and BA variants. `pv88080_regulator_info[]` provides base descriptors that probe mutates with variant-specific registers. Buck ops include mode, voltage, and current-limit support; HVBUCK ops include voltage and enable support.

## Control Flow
`pv88080_i2c_probe()` initializes regmap, obtains variant match data, optionally masks and requests IRQs, then registers BUCK1-3 after filling each descriptor's enable/vsel/current/mode registers. It reads CONF2 and CONF5 to derive min voltage, step, and selector count from `pv88080_buck_vol[]`. Finally it fills and registers HVBUCK. The IRQ handler broadcasts under-voltage and over-temperature notifier events to all registered regulators and clears event bits.

## Dependencies
The file depends on I2C match data, OF matching, regmap, regulator core, interrupts, optional platform init data, and the local `pv88080-regulator.h` register definitions.

## Integration Points
OF compatibles are `pvs,pv88080`, `pvs,pv88080-aa`, and `pvs,pv88080-ba`; I2C IDs mirror those names and carry variant register-map pointers. Regulator child nodes under `regulators` match `BUCK1`, `BUCK2`, `BUCK3`, and `HVBUCK` macro names. IRQs are optional but enable notifier propagation.

## Risks
The static descriptor table is mutated at probe time, so multiple devices of different variants could race or share modified descriptor state. `pv88080_hvbuck_ops` repeats the `.enable` initializer. CONF2/CONF5 derived values index `pv88080_buck_vol[]` without explicit bounds checks beyond the one-bit masks. IRQ events are broadcast to all regulators rather than per rail.

## Test/Build Signals
Build with I2C, OF, REGMAP, REGULATOR, and IRQ support. Runtime tests should cover AA and BA match data, dynamic voltage range calculation for all three bucks, current-limit set/get, mode set/get, HVBUCK registration, optional no-IRQ probing, and notifier delivery for EVENT_A faults.
