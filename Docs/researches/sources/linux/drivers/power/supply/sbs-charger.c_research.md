# Research: sources/linux/drivers/power/supply/sbs-charger.c

## Purpose
`sbs-charger.c` is an I2C driver for Smart Battery Charger compliant devices. It reports charger online/present/status/health using the SBS charger status register and uses either an interrupt or polling loop to update the power_supply core.

## Important APIs and Data Structures
- `struct sbs_info` stores I2C client, registered mains power supply, regmap, delayed work, and last status register value.
- `sbs_get_property()` maps cached status bits to `PRESENT`, `ONLINE`, `STATUS`, and `HEALTH`.
- `sbs_check_state()` reads the status register and emits `power_supply_changed()` when it changes.
- `sbs_regmap` defines 8-bit registers, 16-bit little-endian SMBus values, readable range, and volatile status register.

## Control Flow
- `sbs_probe()` clones a descriptor, allocates state, initializes regmap, verifies communication by reading status, registers the mains power supply, and either requests a threaded IRQ or starts 500 ms polling via delayed work.
- Interrupt mode calls `sbs_irq_thread()`, which checks state and returns `IRQ_HANDLED` only on change.
- Polling mode repeatedly calls `sbs_check_state()` and reschedules itself.

## Dependencies
- I2C, regmap, threaded IRQs, devm delayed work helpers, and power_supply.
- OF compatible is `sbs,sbs-charger`; I2C ID is `sbs-charger`.

## Integration Points
- Registers a `POWER_SUPPLY_TYPE_MAINS` supply named `sbs-<dev>`.
- The driver can operate without an IRQ, making it suitable for SBS charger implementations that omit interrupt wiring.

## Risks
- `HEALTH` handling sets COLD and then can overwrite it with GOOD when HOT is not set because the second condition has an `else`; simultaneous or cold-only states may be reported incorrectly.
- Properties use cached `last_state`, so reads are only as fresh as IRQ/poll updates.
- Polling every 500 ms can be noisy on slow SMBus links.

## Test/Build Signals
- Build signal is `module_i2c_driver(sbs_driver)`.
- Runtime checks should test IRQ and polling modes, status-bit transitions, health-bit combinations, and little-endian regmap reads.
