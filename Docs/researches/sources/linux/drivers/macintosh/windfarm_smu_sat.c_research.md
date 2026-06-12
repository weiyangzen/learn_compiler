# Research: sources/linux/drivers/macintosh/windfarm_smu_sat.c

## Purpose
`windfarm_smu_sat.c` supports SMU satellite I2C controllers that provide per-core voltage, current, temperature, power sensors, and access to SAT-local SDB partitions. It is mainly used by multi-core G5 policies.

## Important APIs/Data Structures
`struct wf_sat` stores the SAT id, I2C client, OF node, cached 16-byte reading block, mutex, sensors list, and refcount. `struct wf_sat_sensor` maps one or two cooked sensor indexes into a Windfarm sensor. The exported API is `smu_sat_get_sdb_partition()`.

## Control Flow
Probe allocates SAT state, scans child nodes with cooked sensor registers `0x30..0x37`, derives chip/core from `location`, creates `cpu-voltage-N`, `cpu-current-N`, and `cpu-temp-N` sensors, then synthesizes `cpu-power-N` sensors when voltage/current pairs exist. Sensor reads refresh a cached block if older than 800 ms and convert indexed words into fixed-point values. Removal unregisters sensors and releases the SAT.

## Dependencies
The driver depends on I2C SMBus block/word operations, OF child-node metadata, Windfarm core, SMU SDB layout definitions, jiffies, and mutex/refcount primitives.

## Integration Points
`windfarm_pm112.c` uses `smu_sat_get_sdb_partition()` for per-core FVT and CPU PID data and consumes `cpu-temp-*`/`cpu-power-*`. Other policies can consume the voltage/current/temp/power sensors through Windfarm registration.

## Risks
Only two SAT ids are supported through `sats[2]`. The code assumes `location` format `CPU [AB][01] ...` and one CPU chip per SAT. `smu_sat_get_sdb_partition()` allocates memory for returned partitions; callers must free it, as `pm112` does. The subset shows duplicated `reg = of_get_property()` lines, which are harmless but indicate source churn.

## Test/Build Signals
Build coverage needs I2C, Windfarm, and SMU SDB definitions. Runtime validation should show sensor registration for each core, cache refresh no more frequently than 800 ms under repeated reads, correct power synthesis, and successful SAT SDB partition reads for CPU PID setup.
