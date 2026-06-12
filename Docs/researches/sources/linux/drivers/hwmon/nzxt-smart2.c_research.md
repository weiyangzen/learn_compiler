# Research: sources/linux/drivers/hwmon/nzxt-smart2.c

## Purpose
This HID hwmon driver supports NZXT Smart Device V2 and RGB & Fan Controller devices. It exposes three fan channels with RPM, PWM duty, PWM enable state, voltage, current, labels, and a configurable status update interval.

## Important APIs/data structures
- `struct drvdata` stores HID/hwmon handles, cached fan duty/RPM/voltage/current/type arrays, report-received flags, a wait queue, a mutex, update interval, and the shared output report buffer.
- Packed report structures model static data, fan configuration reports, fan status reports, and set-fan-speed output reports.
- `handle_fan_config_report()` records detected fan types and wakes waiters.
- `handle_fan_status_report()` updates speed/PWM or voltage/current caches after fan detection has completed.
- `set_pwm()`, `set_pwm_enable()`, and `set_update_interval()` implement writable hwmon controls.
- `nzxt_smart2_chip_info` exposes fan, pwm, voltage, current, and chip update interval channels.

## Control flow
Probe allocates state, initializes the wait queue and mutex, parses/starts/opens HID with hidraw, starts device I/O, sends detect-fans and update-interval commands, and registers hwmon. Raw events dispatch by input report id to config or status handlers. HWMON reads wait for the required report type under the wait-queue lock, return cached values, and expose absent fans through enable/status semantics. Writes serialize output reports through the mutex and update cached PWM duty immediately after successful writes.

## Dependencies
The driver depends on HID, hwmon, wait queues, spinlock-protected wait queue state, mutexes, math helpers, unaligned little-endian reads, and the NZXT HID report protocol. It keeps hidraw enabled for userspace compatibility.

## Integration points
It binds several NZXT USB product ids using a late-registered `hid_driver` named `nzxt-smart2`. It integrates with hwmon through the `hwmon_chip_info` callback API and with power management through `reset_resume`, which clears received flags and reinitializes the device.

## Risks
The driver deliberately ignores fan status until fan configuration has been received because detection resets PWM values. Userspace hidraw commands can race with kernel expectations, so unexpected fan type changes are warned and cached. `pwm*_enable` is a compatibility workaround rather than a full mode control. Update interval encoding is approximate, and reads can block interruptibly until reports arrive.

## Test/build signals
Build signals require HID and hwmon support. Runtime signals include fan config report `0x61` before status is trusted, PWM and voltage status reports waking readers, fan labels and values for all three channels, PWM writes returning immediately and later matching status reports, update interval round-tripping through the control byte mapping, and reset-resume causing fresh detection.
