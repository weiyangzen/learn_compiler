# Research: sources/linux/include/linux/regulator/tps51632-regulator.h

## Purpose
This header defines platform data for the TI TPS51632 regulator, a D-CAP step-down controller with serial VID and DVFS support. It lets non-firmware or legacy board integration pass regulator initialization and PWM-DVFS policy into the driver.

## Important APIs/data structures
The central type is `struct tps51632_regulator_platform_data`. It contains `reg_init_data`, `enable_pwm_dvfs`, `dvfs_step_20mV`, `max_voltage_uV`, and `base_voltage_uV`. These fields describe regulator constraints and how PWM DVFS voltage scaling should be interpreted.

## Control flow
The header contains no functions. At probe time, a TPS51632 driver can consume this structure, register the regulator using `reg_init_data`, and choose DVFS calculation paths depending on the booleans and voltage bounds.

## Dependencies
The struct refers to `struct regulator_init_data` and `bool`, but the header does not include their defining headers. It relies on includers using normal regulator-driver include ordering.

## Integration points
It integrates with regulator driver probe paths, board files, and platform-device data. The voltage fields are used to align driver DVFS behavior with board power design.

## Risks
Wrong DVFS flags or voltage bounds can produce unsafe voltage requests or prevent expected scaling. Because this is platform data, stale board definitions are a risk when the driver behavior evolves.

## Test/build signals
Build tests should cover drivers and board files including this header. Runtime signals include successful regulator registration, expected constraints in regulator debug output, and DVFS transitions matching the configured step size and min/max assumptions.
