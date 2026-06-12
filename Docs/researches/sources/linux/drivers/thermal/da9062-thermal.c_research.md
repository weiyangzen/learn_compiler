# Research: sources/linux/drivers/thermal/da9062-thermal.c

## Purpose
This platform driver exposes the DA9062/DA9061 PMIC junction over-temperature indicator as a thermal zone with a fixed hot trip. It also handles PMIC thermal interrupts by temporarily polling until the over-temperature latch clears.

## Important APIs/Data Structures
`struct da9062_thermal` stores the parent DA9062 device, thermal zone, delayed work, IRQ, and configuration. `struct da9062_thermal_config` names the zone. The thermal callback `da9062_thermal_get_temp()` reports either 125 C or 0 based on PMIC event bits.

## Control Flow
Probe reads an optional polling-period property, allocates state, registers a thermal zone with one hot trip, enables it, obtains the `"THERMAL"` IRQ, and requests a threaded IRQ. The IRQ handler disables the IRQ and queues work. The worker clears the event, checks status, updates the thermal zone, requeues while still hot, and re-enables the IRQ after cooling.

## Dependencies
The file depends on DA9062 MFD core/register definitions, regmap, platform IRQs, delayed work, OF matching, and thermal-zone registration.

## Integration Points
It binds `"dlg,da9062-thermal"` and uses the parent MFD-provided `struct da9062` regmap. Thermal user space observes the hot trip through the normal thermal framework.

## Risks
This is not a continuous temperature sensor; consumers must handle binary hot/not-hot values. IRQ disable/re-enable and delayed work cancellation must stay balanced on remove. Wrong polling intervals can spam events or delay recovery.

## Test/Build Signals
Build with the DA9062 MFD and thermal framework. Runtime signals are successful `"THERMAL"` IRQ request, hot-trip uevents on PMIC over-temperature, and no delayed work after driver removal.
