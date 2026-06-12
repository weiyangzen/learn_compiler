# Research: sources/linux/drivers/macintosh/windfarm_pm121.c

## Purpose
`windfarm_pm121.c` implements the thermal policy for `PowerMac12,1` iMac G5 iSight systems. It manages CPU, hard-drive, optical-drive, GPU, and northbridge/Kodiak thermal loops with model-specific target corrections and inter-fan dependencies.

## Important APIs/Data Structures
Important state includes named sensor pointers, `controls[N_CONTROLS]`, `pm121_sys_state[]`, `pm121_cpu_state`, `corrections[][]`, and `pm121_connection`. `struct pm121_sys_param` maps each system loop to a sensor, gains, target, and control. Key functions are `pm121_correct()`, `pm121_connect()`, `pm121_create_sys_fans()`, `pm121_sys_fans_tick()`, `pm121_create_cpu_fans()`, `pm121_cpu_fans_tick()`, and `pm121_tick()`.

## Control Flow
Init gates on `PowerMac12,1`, reads SMU sensor-tree model id, chooses a model connection, requests provider modules, and registers on the `windfarm` platform device. Notifier callbacks collect all required controls and sensors. The first tick creates four system fan loops and one CPU loop; subsequent ticks compute average CPU power, run system loops in dependency order, run CPU PID, apply correction/rubber-band logic, and update controls unless in failure.

## Dependencies
The file depends on Windfarm core, PID helpers, SMU SDB partitions (`SENSORTREE`, `CPUPIDDATA`, `FVT`), SMU/LM75/MAX6690 sensor providers, SMU controls, SAT support, and cpufreq clamp.

## Integration Points
It consumes control names `optical-drive-fan`, `hard-drive-fan`, `cpu-fan`, and `cpufreq-clamp`, plus sensors `cpu-temp`, `cpu-current`, `cpu-voltage`, `cpu-power`, `hard-drive-temp`, `optical-drive-temp`, `incoming-air-temp`, `north-bridge-temp`, and `gpu-temp`.

## Risks
The subset shows duplicated `pm121_connect()` application in the system loop and a `loop_names` initializer with more strings than `N_LOOPS`, both worth build-review attention. `pm121_connection = &pm121_connections[pm121_mach_model - 2]` assumes model ids 2 or 3. Average power is computed from CPU PID history before the CPU loop has populated much real history.

## Test/Build Signals
Build validation should catch initializer and syntax issues. Runtime validation requires model 2/3 SDB data, all named controls/sensors, creation of five PID states, failure-mode fan maxing, and `wf_set_overtemp()`/`wf_clear_overtemp()` behavior when CPU temperature crosses `tmax`.
