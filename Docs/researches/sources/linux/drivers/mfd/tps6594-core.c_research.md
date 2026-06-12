# Research: sources/linux/drivers/mfd/tps6594-core.c

## Purpose
This shared core supports LP8764, TPS65224, TPS652G1, TPS6593, and TPS6594 PMIC families. It selects variant-specific MFD children and IRQ maps, optionally synchronizes CRC enablement across multi-PMIC systems, keeps the PMIC active, and registers power-off support.

## Important APIs/Data Structures
Resource arrays define IRQ resources for regulators, pinctrl, PFSM, ESM, RTC, ADC, and power-button children. `tps6594_irqs[]`, `tps65224_irqs[]`, and `tps652g1_irqs[]` provide regmap IRQ mappings, with custom register lookup functions. `tps6594_volatile_table` and `tps65224_volatile_table` are exported for transports. `tps6594_device_init()` is the exported common initializer.

## Control Flow
`tps6594_device_init()` optionally calls `tps6594_enable_crc()`, sets NSLEEP triggers to keep the PMIC active, chooses the IRQ chip and cell set by `tps->chip_id`, assigns per-device IRQ chip data/name, registers regmap IRQs, adds common children, conditionally adds a TPS65224/TPS652G1 power-button child based on PB/GPIO3 configuration, conditionally adds RTC for supported variants, and registers a power-off handler for system power controllers.

## Dependencies
The core depends on regmap, regmap-irq, MFD core, OF properties, bitfield helpers, completions, delays, reboot/sys-off APIs, and `linux/mfd/tps6594.h`.

## Integration Points
I2C and SPI transport files supply `struct tps6594`, chip ID, bus-backed regmap, IRQ, register identity, and CRC request. Child drivers bind to shared names such as `tps6594-regulator`, `tps6594-pinctrl`, `tps6594-pfsm`, and `tps6594-rtc`.

## Risks
The IRQ chip structures are mutable globals; the code writes `irq_drv_data` and dynamically allocated names before registration. CRC synchronization depends on the `ti,primary-pmic` property and a global completion, so secondary PMICs can time out. Post-IRQ cleanup is needed when CRC writes to read-only bits trigger communication error interrupts.

## Test/Build Signals
Signals include CRC enable/check logs, successful regmap IRQ registration, variant-correct child sets, optional power-button and RTC child creation, and power-off trigger writes on system-power-controller nodes.
