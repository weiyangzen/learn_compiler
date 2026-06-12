# Research: sources/linux/drivers/macintosh/windfarm_smu_sensors.c

## Purpose
`windfarm_smu_sensors.c` creates Windfarm sensors backed by SMU ADC channels and SMU calibration partitions. It exposes CPU temperature, current, voltage, slots power, and a synthesized CPU power sensor.

## Important APIs/Data Structures
Calibration pointers include `cpuvcp`, `cpudiode`, `slotspow`, and `debugswitches`. `struct smu_ad_sensor` wraps basic ADC-backed sensors. `struct smu_cpu_power_sensor` combines voltage and current sensor references and optional fake-voltage/quadratic transforms. Sensor ops include `smu_cputemp_get()`, `smu_cpuamp_get()`, `smu_cpuvolt_get()`, `smu_slotspow_get()`, and `smu_cpu_power_get()`.

## Control Flow
Module init requires `smu_present()`, fetches relevant SDB partitions, finds the SMU `sensors` OF child, creates recognized basic sensors from node type/location/reg, remembers voltage/current sensors, and creates `cpu-power` if both exist. Reads queue SMU ADC commands, apply calibration scales/offsets, and return 16.16 fixed-point values. Exit unregisters the composite power sensor and then all basic sensors.

## Dependencies
The file depends on SMU command/completion APIs, SMU SDB partition layouts, OF properties, Windfarm core, and kernel list management.

## Integration Points
`windfarm_pm81.c`, `windfarm_pm91.c`, and `windfarm_pm121.c` consume `cpu-temp`, `cpu-current`, `cpu-voltage`, `cpu-power`, and `slots-power`. Composite power sensor lifetime is protected with `wf_get_sensor()`/`wf_put_sensor()` references on voltage/current sensors.

## Risks
Missing SDB calibration partitions prevent creation of related sensors. The fake-voltage path is controlled by debug switches and changes CPU power semantics. The subset includes a duplicated `ads->sens.name = "cpu-temp";` assignment, harmless but worth noting. `smu_read_adc()` expects exactly two reply bytes.

## Test/Build Signals
Build tests require SMU SDB structures and Windfarm symbols. Runtime validation should confirm recognized OF sensor nodes register with stable names, ADC command failures propagate, CPU power appears only when voltage/current exist, and quadratic/fake-voltage modes are logged or observable on supported models.
