# Research: sources/linux/drivers/macintosh/windfarm_fcu_controls.c

## Purpose
`windfarm_fcu_controls.c` exposes Fan Control Unit (FCU) fan and pump channels as Windfarm controls for older G5 systems. It translates device-tree FCU child nodes, or hard-coded PowerMac7,2 defaults, into named RPM/PWM controls consumed by machine policy modules.

## Important APIs/Data Structures
`struct wf_fcu_priv` stores the I2C client, lock, registered fan list, reference count, and RPM shift. `struct wf_fcu_fan` wraps each `wf_control` with FCU id, min/max, target, and parent pointer. The important operations are `wf_fcu_fan_set_rpm()`, `wf_fcu_fan_get_rpm()`, `wf_fcu_fan_set_pwm()`, `wf_fcu_fan_get_pwm()`, and the `wf_fcu_fan_{rpm,pwm}_ops` tables.

## Control Flow
Probe allocates private state, initializes the FCU by enabling active RPM/PWM fans and reading the RPM shift, then tries `wf_fcu_lookup_fans()` against device-tree children. If none are found, `wf_fcu_default_fans()` creates a PowerMac7,2 set. Each fan is named through location translation and registered with Windfarm. Removal walks `fan_list`, unregisters each control, and releases the FCU state.

## Dependencies
The driver depends on I2C transfers, OF node properties (`location`, `reg`, device type), `windfarm.h`, and `windfarm_mpu.h` for CPU fan and pump min/max calibration from MPU EEPROM data.

## Integration Points
`windfarm_pm72.c` and `windfarm_rm31.c` expect control names such as `cpu-front-fan-0`, `cpu-rear-fan-0`, `cpu-pump-0`, `backside-fan`, `slots-fan`, and `drive-bay-fan`. The Windfarm core provides sysfs and notifier distribution.

## Risks
The source contains duplicated text around the `strncmp()` condition in `wf_fcu_lookup_fans()` and a duplicated `return 0` in `wf_fcu_fan_set_pwm()`; the latter is harmless, while the former should be watched as a possible corpus or merge artifact. I2C retry loops can wait up to roughly one second per read/write failure. Min/max calibration falls back for suspicious pump EEPROM data, which is pragmatic but can hide bad platform data.

## Test/Build Signals
Build coverage needs I2C, OF, Windfarm, and PowerMac MPU definitions. Runtime signals include successful `wf_fcu: FCU Initialized` debug output, creation of expected Windfarm controls, correct RPM/PWM min/max values, and failure returns of `-EFAULT` or `-ENXIO` when FCU failure/active bits indicate hardware problems.
