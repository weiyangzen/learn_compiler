# Research: sources/linux/drivers/macintosh/windfarm_pm91.c

## Purpose
`windfarm_pm91.c` implements thermal policy for single-CPU desktop G5 `PowerMac9,1`. It controls CPU fans, drive-bay fan, slots fan, and cpufreq clamp using SMU sensor data and Windfarm controls.

## Important APIs/Data Structures
The file tracks CPU power/temp, HD temp, slots power, CPU fan controls (`fan_cpu_main`, `fan_cpu_second`, `fan_cpu_third`), `fan_hd`, `fan_slots`, and `cpufreq_clamp`. Loop state is held in `wf_smu_cpu_fans`, `wf_smu_drive_fans`, and `wf_smu_slots_fans`.

## Control Flow
Init gates on `PowerMac9,1`, requests providers if modular, and registers a `windfarm` platform driver. Notifier callbacks acquire controls and sensors by name. The first tick creates drive, slots, and CPU loops. Later ticks run the drive and slots generic PID loops plus the CPU-specific PID loop, then transition failure states by maxing fans and clamping cpufreq or clearing clamp and readjusting.

## Dependencies
The driver depends on Windfarm core, PID helpers, SMU SDB partitions for CPU PID/FVT data, SMU controls/sensors, LM75 temperature sensors, cpufreq clamp, OF machine matching, and platform device infrastructure.

## Integration Points
It consumes `cpu-power`, `cpu-temp`, `hd-temp`, `slots-power`, `cpu-rear-fan-0`, `cpu-rear-fan-1`, `cpu-front-fan-0`, `drive-bay-fan`, `slots-fan`, and `cpufreq-clamp`. Overtemperature is reported through `wf_set_overtemp()`.

## Risks
The subset shows duplicated sensor reads and duplicated `if (fan_slots)` lines, so compilation/static analysis is important. The AGP-specific Darwin mode is intentionally not implemented. CPU PID depends on SMU SDB data; missing data forces max fan and cpufreq clamp.

## Test/Build Signals
Build validation should catch duplicated or malformed statements. Runtime validation should show object binding completion, creation of three loop states, HD/slots PID cadence, CPU overtemperature triggering Windfarm overtemp notification, and failure recovery unclamping CPU frequency.
