# Research: sources/linux/drivers/input/misc/max8997_haptic.c

## Purpose
`max8997_haptic.c` is a force-feedback haptic driver for the MAX8997 PMIC. It supports internal haptic patterns and external PWM mode, exposing a memless rumble input device.

## Important APIs/Data Structures
`struct max8997_haptic` stores device pointers, haptic I2C client, input device, regulator, work item, mutex, enable state, rumble level, PWM details, motor type, pulse mode, and internal pattern fields. Platform data from `max8997_haptic_platform_data` supplies PWM period, motor type, pulse mode, divisor, and pattern configuration.

## Control Flow
Probe retrieves MAX8997 platform data, allocates state and input, initializes work and mutex, copies haptic configuration, obtains PWM for external mode, obtains the `inmotor` regulator, creates a memless FF rumble device, registers input, and stores driver data. Rumble effects choose strong or weak magnitude, store it as `level`, and schedule work. Work enables or disables the motor. Enable locks, writes internal duty if needed, enables the regulator, configures haptic registers, and applies PWM in external mode. Disable locks, clears enable state, writes haptic config, disables PWM if external, and disables the regulator. Close and suspend force the motor off.

## Dependencies
The driver depends on the MAX8997 MFD, haptic platform data, regulator framework, PWM framework, input FF memless support, workqueues, mutexes, and platform-device IDs.

## Integration Points
It integrates with userspace through `EV_FF/FF_RUMBLE`, with board power through regulator `inmotor`, with external waveform generation through PWM, and with legacy board configuration through parent platform data.

## Risks
The driver requires platform data and does not parse OF properties here, so missing board data prevents probe. Register writes through `max8997_write_reg()` in configuration helpers do not propagate errors. The rumble `level` is assigned from a 16-bit magnitude but used as a percentage in several formulas, so effective scaling depends on historical expectations. Manual resource management increases cleanup complexity versus devm-managed resources.

## Test/Build Signals
Build signals include MAX8997 MFD, PWM, regulator, and input FF support. Runtime tests should cover platform-data validation, internal and external modes, PWM/regulator acquisition, FF device creation, strong/weak rumble effects, close/suspend shutdown, and cleanup on failed probe paths.
