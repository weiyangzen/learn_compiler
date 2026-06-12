# Research: sources/linux/arch/sparc/kernel/devices.c

## Purpose
Performs early PROM device-tree scanning for CPU nodes and basic platform devices needed during SPARC boot.

## Important APIs/Data Structures
- `cpu_find_by_instance()`, `cpu_find_by_mid()`, and `cpu_get_hwmid()` expose CPU-node lookup helpers based on PROM instance or MID values.
- Internal helpers `cpu_mid_prop()`, `check_cpu_node()`, `__cpu_find_by()`, `cpu_instance_compare()`, and `cpu_mid_compare()` implement the traversal/matching logic.
- `device_scan()` is the main early-boot entry point.

## Control Flow
Lookup helpers iterate PROM `cpu` nodes, comparing either enumeration index or MID and applying sun4m-specific MID truncation rules. `device_scan()` prints a boot banner, and on non-SMP builds it resolves CPU instance 0 to read the `clock-frequency` property into `cpu_data(0).clock_tick`. It then triggers `auxio_probe()` and `auxio_power_probe()` so low-level board-control devices are initialized early.

## Dependencies
Depends on PROM/OF traversal, CPU-model globals, per-CPU data, and the AUXIO probing functions defined in the width-specific AUXIO implementation files.

## Integration Points
This is early platform-discovery glue used during architecture boot before higher-level device drivers take over.

## Risks
PROM tree variability is the main hazard. The code already contains sun4m/sun4d special cases and halts the machine if essential CPU nodes are missing in certain non-SMP cases. MID truncation rules must stay consistent with the rest of the boot CPU-ID logic.

## Test/Build Signals
Build signal is `devices.o` under `CONFIG_SPARC32`. Runtime signals are successful CPU-node lookup, clock-frequency discovery, and AUXIO probing during boot.
