# Research: sources/linux/drivers/platform/x86/gpd-pocket-fan.c

## Purpose
This platform driver controls the GPD Pocket fan through two GPIOs, using CPU thermal zones and AC power state to choose a discrete fan speed.

## Important APIs/data structures
`struct gpd_pocket_fan_data` stores thermal zone pointers, two GPIO descriptors, delayed work, and last speed. Module parameters configure three temperature limits, hysteresis, and minimum fan speed on AC.

## Control flow
Probe validates module parameters, allocates state, initializes autocancel delayed work, obtains `soc_dts0` and `soc_dts1` thermal zones, gets two GPIOs, and forces an immediate update. The worker reads both temperatures, uses the maximum, raises speed when crossing limits, lowers speed only after hysteresis, enforces the AC minimum speed, kick-starts the motor at max from off, sets GPIO outputs, and reschedules itself with a speed-dependent interval. Suspend cancels work and sets minimum speed; resume forces a fresh update.

## Dependencies
It depends on ACPI platform matching for `FAN02501`, thermal zones, GPIO descriptors, power_supply system-supplied status, delayed work, and PM sleep callbacks.

## Integration points
The driver has no user-visible hwmon interface; tuning is through module parameters and control is via GPIOs associated with the ACPI platform device.

## Risks
Probe defers until both thermal zones exist. Bad module parameter values are reset to defaults. If temperature reads fail at runtime, the fan is forced to maximum speed.

## Test/build signals
Runtime signals include successful GPIO acquisition, repeated delayed work execution, fan GPIO changes at configured thresholds, and safe behavior across suspend/resume.
