# Research: sources/linux/drivers/macintosh/windfarm_pm81.c

## Purpose
`windfarm_pm81.c` provides Windfarm thermal policy for iMac G5 `PowerMac8,1` and `PowerMac8,2`. It implements a CPU fan PID loop and a model-specific system/drive fan loop derived from Darwin configuration data.

## Important APIs/Data Structures
Important state includes `wf_smu_mach_model`, CPU/HD sensor pointers, `fan_cpu_main`, `fan_hd`, `fan_system`, `cpufreq_clamp`, `wf_smu_sys_fans`, and `wf_smu_cpu_fans`. `struct wf_smu_sys_fans_param` stores per-model PID gains and two linear scale/offset pairs. `struct wf_smu_cpu_fans_state` wraps CPU PID state and sibling scale/offset correction.

## Control Flow
Init gates on PowerMac8,1/8,2, reads SMU sensor-tree model id, optionally requests provider modules, and registers a platform driver. Notifier callbacks collect named controls/sensors. The first tick creates system and CPU loops. Each tick runs HD/system PID at a 5-second cadence and CPU PID every second, applies model-specific scaling between loops, handles failures, clamps cpufreq, and notifies the Windfarm core on overtemperature.

## Dependencies
The driver depends on Windfarm core, PID helpers, SMU SDB partitions (`SENSORTREE`, `CPUPIDDATA`, `FVT`), SMU controls/sensors, LM75 sensors, cpufreq clamp, OF matching, and platform devices.

## Integration Points
It consumes `cpu-power`, `cpu-temp`, `hd-temp`, `cpu-fan`, `system-fan`, optional `drive-bay-fan`, and `cpufreq-clamp`. It exports no provider objects itself; it is a Windfarm notifier client.

## Risks
The subset includes duplicated initializer and `if (cpufreq_clamp)` lines that should be reviewed by compilation. Removal uses a fixed `msleep(1000)` for notifier/sysfs race avoidance, reflecting known lifetime uncertainty. CPU `tmax` assumes operating point 0 because cpufreq integration is not modeled.

## Test/Build Signals
Build should exercise the SMU SDB structures and Windfarm core symbols. Runtime checks should verify model id detection, all object bindings, first-tick PID creation, 5-second system fan cadence, failure transition to max fans/clamp, and normal transition back to unclamped readjustment.
