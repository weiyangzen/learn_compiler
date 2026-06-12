# Research: sources/linux/drivers/macintosh/windfarm_rm31.c

## Purpose
`windfarm_rm31.c` implements Windfarm thermal control for `RackMac3,1` Xserve G5. It coordinates per-CPU triple fan groups, backside fan, slots fan, DIMM temperature clamping, and cpufreq clamp.

## Important APIs/Data Structures
The driver stores CPU diode/voltage/current sensors, `backside_temp`, `slots_temp`, `dimms_temp`, `cpu_fans[NR_CHIPS][3]`, `backside_fan`, `slots_fan`, `cpu_mpu_data[]`, `cpu_pid[]`, `backside_pid`, `slots_pid`, `dimms_pid`, and `dimms_output_clamp`. Key routines are `cpu_setup_pid()`, `cpu_fans_tick()`, `backside_fan_tick()`, `slots_fan_tick()`, and `rm31_tick()`.

## Control Flow
Init gates on RackMac3,1, counts CPU nodes, loads MPU data, requests provider modules, and registers a Windfarm platform client. Notifier callbacks bind FCU controls and temperature/current/voltage sensors. On first complete tick, CPU, backside/DIMMs, and slots PID loops are initialized. Each tick runs backside and slots loops first, then CPU fans so DIMM output can clamp CPU fan minimums.

## Dependencies
The file depends on Windfarm core, PID helpers, MPU data, LM75/LM87/MAX6690/AD7417 sensor providers, FCU controls, cpufreq clamp, OF machine matching, platform devices, and poweroff support for critical CPU temperature.

## Integration Points
It expects `cpu-fan-a/b/c-0/1`, `backside-fan`, `slots-fan`, `cpufreq-clamp`, `cpu-diode-temp-*`, `cpu-voltage-*`, `cpu-current-*`, `backside-temp`, `slots-temp`, and `dimms-temp`. `dimms-temp` is provided by the LM87 driver in this file set.

## Risks
The subset contains duplicated debug/comment lines and repeated `HIGH_OVER_IMMEDIATE`, which should be checked in build/static review. DIMM control clamps CPU fans through a shared global, so ordering in `rm31_tick()` is functionally important. Missing MPU data prevents load; runtime sensor failures force max fan and clamp.

## Test/Build Signals
Build coverage needs all Windfarm provider symbols and RackMac-specific sensors. Runtime signals include RackMac machine gate success, MPU lookup for each chip, creation of `dimms-temp`, first tick loop start logs, and fan max/clamp response to failed sensor reads or forced overtemperature.
