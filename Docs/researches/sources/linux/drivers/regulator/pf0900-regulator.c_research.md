# Research: sources/linux/drivers/regulator/pf0900-regulator.c

## Purpose
This is a standalone I2C regulator driver for the NXP PF0900 PMIC. It exposes five switching regulators, three LDOs, and VAON through the regulator framework, supports optional I2C CRC checking, and forwards PMIC regulator fault interrupts into regulator notifier events.

## Important APIs/Data Structures
`struct pf0900` holds device state, regmap, IRQ, I2C address, CRC enablement, and registered `rdevs`. `struct pf0900_regulator_desc` wraps `struct regulator_desc` with suspend enable and suspend voltage metadata. The `pf0900_regulators[]` table defines descriptors for `sw1` through `sw5`, `ldo1` through `ldo3`, and `vaon`. Regulator ops are split into VAON table-voltage ops, DVS buck ops with suspend voltage and ramp support, and LDO ops.

## Control Flow
`pf0900_i2c_probe()` requires an IRQ, reads match data, initializes a custom regmap bus, reads device ID/family registers, registers every descriptor, requests a threaded IRQ, clears the power-up interrupt, masks PWRUP, and unmasks switch/LDO over-current, under-voltage, and over-voltage interrupts. Regmap reads and writes route through `pf0900_regmap_read()` and `pf0900_regmap_write()`, which optionally pack/unpack CRC bytes. Suspend callbacks update standby mode and standby voltage registers. `pf0900_irq_handler()` scans the configured interrupt-status registers, clears asserted bits, maps them to regulator indices, and calls the regulator notifier chain.

## Dependencies
The driver depends on I2C, regmap, regulator core, OF matching, IRQ handling, and optional `nxp,i2c-crc-enable` in device tree. It uses `FIELD_GET/PREP`, `GENMASK`, and linear/table regulator voltage helpers from the kernel regulator framework.

## Integration Points
Device tree compatible `nxp,pf0900` selects `pf0900_drvdata`. Regulator child nodes are expected under `regulators` with names matching `sw1`, `sw2`, `sw3`, `sw4`, `sw5`, `ldo1`, `ldo2`, `ldo3`, and `vaon`. Consumers receive regulator fault notifications for over-current warning, under-voltage warning, and over-voltage warning.

## Risks
`struct pf0900` contains a duplicated `struct device *dev` member, which would be a compile-time issue in normal C. CRC mode depends on SMBus word ordering and on the slave address plus R/W bit matching the PMIC CRC format. VAON advertises `n_voltages` as three while the table has four entries including selector zero, so selector handling needs hardware validation. IRQ notification assumes all `rdevs` are registered and that interrupt bits line up with regulator array indexes.

## Test/Build Signals
Build coverage should include this file with I2C, OF, REGMAP, and REGULATOR enabled. Runtime signals are successful device ID/family reads, successful registration of all nine regulators, correct behavior with and without `nxp,i2c-crc-enable`, suspend voltage writes to standby registers, and notifier events after injected SW/LDO ILIM/UV/OV interrupts.
