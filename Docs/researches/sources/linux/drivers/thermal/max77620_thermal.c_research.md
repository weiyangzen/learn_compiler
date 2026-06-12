# Research: sources/linux/drivers/thermal/max77620_thermal.c

## Purpose
`max77620_thermal.c` exposes Maxim MAX77620 PMIC junction alarm status as a thermal zone. The PMIC does not provide a continuous die temperature, so the driver reports fixed temperatures based on alarm threshold bits.

## Important APIs and Data Structures
`struct max77620_therm_info` stores the child device, parent regmap, thermal zone, and two alarm IRQs. `max77620_thermal_read_temp()` reads `MAX77620_REG_STATLBT` and reports 100 C, 120 C, or 140 C in millidegrees. `max77620_thermal_irq()` logs alarm severity and updates the thermal zone.

## Control Flow
Probe allocates state, gets two platform IRQs, obtains the parent regmap, points the child OF node at the parent, registers thermal zone 0, and requests threaded shared IRQ handlers for both alarms. Reads map alarm status bits to fixed temperatures. IRQ handling distinguishes Alarm1 from Alarm2, emits warning or critical logs, and triggers a thermal framework update.

## Dependencies
The driver depends on the MAX77620 MFD definitions, parent regmap, platform child device creation, IRQ support, OF thermal registration, and the thermal core.

## Integration Points
It is instantiated as the `max77620-thermal` platform child of the PMIC MFD. The parent regmap supplies status reads, and the PMIC interrupt controller supplies two thermal alarm IRQs. Thermal policy is configured through the parent/child OF thermal zone.

## Risks
Temperature readings are coarse estimates, not actual die measurements. Probe treats either missing IRQ as `-EINVAL` rather than propagating the exact negative value. The child borrows the parent OF node reference for thermal zone lookup, so parent node correctness matters. IRQ logs can be the first indication of severe PMIC temperature.

## Test and Build Signals
Build coverage requires MAX77620 MFD headers, regmap, IRQ, and thermal OF. Runtime success includes thermal zone registration and updates on both alarm IRQs. Failure signals include missing IRQs, missing parent regmap, thermal zone registration errors, and regmap read failures from `.get_temp`.
