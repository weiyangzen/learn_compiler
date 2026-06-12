# Research: sources/linux/tools/thermal/tmon/sysfs.c

## Purpose
This file implements `tmon` access to the thermal sysfs ABI. It discovers thermal zones and cooling devices, records trip/cooling-device bindings, samples temperatures and cooling states, and writes control states to selected cooling devices.

## Important APIs/Data Structures
Global `struct tmon_platform_data ptdata` stores discovered platform topology. Globals `trec[]` and `cur_thermal_record` hold a small ring of sampled thermal data. Important functions include `sysfs_set_ulong()`, `probe_thermal_sysfs()`, `zone_instance_to_index()`, `update_thermal_data()`, `set_ctrl_state()`, `get_ctrl_state()`, and `free_thermal_data()`, plus private scanners for zones, trip points, and cooling devices.

## Control Flow
`probe_thermal_sysfs()` scans `THERMAL_SYSFS`, counts thermal zones/cooling devices, allocates topology arrays, then calls `scan_tzones()` and `scan_cdevs()`. Zone scanning reads types, trip-point temperatures/types, and `cdev*` symlink bindings. Sampling advances the ring buffer, reads each zone temperature, probes each cooling device current state, and optionally logs a row. Control writes scale a percentage-like state by each controlled device's `max_state` and write `cur_state`.

## Dependencies
It depends on sysfs paths and naming from `tmon.h` (`THERMAL_SYSFS`, `TZONE`, `CDEV`), tmon globals (`target_thermal_zone`, `ctrl_cdev`, `no_control`, `tmon_log`, `p_param`), libc directory/scandir/readlink APIs, and syslog.

## Integration Points
`pid.c` calls `set_ctrl_state()` and `get_ctrl_state()` to affect cooling devices. The main tmon UI/control loop reads `ptdata` and `trec` to display and log thermal state.

## Risks
The parser relies on sysfs filename patterns and `strtok()` mutation. Several fixed-size path buffers assume generated paths fit. Bitmasks such as `1 << cdev_id` can overflow when device ids are large. Some sysfs read helper return values are ignored, so missing files can leave stale or zeroed data.

## Test/Build Signals
Runtime success is discovery logs showing thermal zones/cooling devices, periodic temperature/cooling-state rows in `tmon_log`, and successful writes to controlled `cur_state` files. Build success requires `tmon.h` definitions and ncurses-linked tmon objects.
