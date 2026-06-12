# Research: sources/linux/drivers/macintosh/windfarm_pm112.c

## Purpose
`windfarm_pm112.c` implements the Windfarm thermal policy for `PowerMac11,2`, a dual-core desktop G5 with SMU and PPC970MP processors. It coordinates CPU, backside/U4, slots, drive-bay, and cpufreq clamp controls.

## Important APIs/Data Structures
The driver tracks per-core `sens_cpu_temp[]`, `sens_cpu_power[]`, `cpu_pid[]`, CPU fan controls in `cpu_fans[]`, and auxiliary controls/sensors for hard drive, slots, U4, and cpufreq. Important routines include `create_cpu_loop()`, `cpu_fans_tick()`, `backside_fan_tick()`, `slots_fan_tick()`, `drive_bay_fan_tick()`, and `pm112_tick()`.

## Control Flow
Init gates on `PowerMac11,2`, counts CPU nodes, requests provider modules when built as a module, and registers a platform driver on `windfarm`. The notifier binds named controls and sensors. Once all required objects exist, ticks initialize PID loops from SMU SAT SDB partitions, then run CPU, backside, slots, and drive-bay loops. Failure state clamps cpufreq and maxes fans; clearing failures unclamps and readjusts.

## Dependencies
The file depends on Windfarm core, `windfarm_pid.h`, SMU/SAT partition access via `smu_sat_get_sdb_partition()`, OF machine matching, platform devices, and reboot poweroff for critical CPU overtemperature.

## Integration Points
It consumes controls from SMU/FCU providers and sensors from SMU, SAT, LM75, and MAX6690 providers. It uses `cpufreq-clamp` to reduce heat during any failure. It registers as a Windfarm client through the core notifier.

## Risks
The source contains duplicated lines and an apparent extra brace in `cpu_check_overtemp()` in this subset, which is a significant build-review signal. CPU history is used for overtemperature averaging without first-run initialization like some sibling drivers. SAT partition availability is critical for CPU PID setup; missing data causes permanent fail/max-fan mode.

## Test/Build Signals
Build tests should compile this file with Windfarm, SMU, and SAT symbols. Runtime signals include all required fan/sensor names binding, `windfarm: CPUs control loops started`, SAT PID partition reads, fan speed changes on ticks, and immediate max-fan/cpufreq clamp behavior when a sensor read fails.
