# Research: sources/linux/tools/thermal/tmon/tmon.h

## Purpose
This header defines the shared constants, global state, data models, and function contracts for TMON. It is the interface connecting the main program, ncurses UI, thermal sysfs probing, PID control, and cooling-device control.

## Important APIs/Data Structures
Important constants include thermal limits (`MAX_DISP_TEMP`, `MAX_CTRL_TEMP`, `MIN_CTRL_TEMP`, `MAX_TEMP_KC`), topology limits (`MAX_NR_TZONE`, `MAX_NR_CDEV`, `MAX_NR_TRIP`), display layout constants, `TMON_LOG_FILE`, sysfs names, and color-pair IDs. Core structures are `thermal_data_record`, `cdev_info`, `trip_point`, `tz_info`, `tmon_platform_data`, `control_ops`, and `pid_params`. It declares global objects such as `ptdata`, `p_param`, `tmon_log`, `trec[]`, `trip_type_name[]`, and control flags like `no_control` and `tmon_exit`.

## Control Flow
The header does not implement control flow, but it shapes module interactions: `tmon.c` drives startup and loop cadence, sysfs code populates `ptdata` and `trec`, PID code implements `init_thermal_controller()` and `controller_handler()`, and `tui.c` renders and mutates settings through declared UI helpers.

## Dependencies
It includes `<sys/time.h>` and `<pthread.h>` because shared records and globals expose `timeval` and `pthread_mutex_t`. Consumers also need ncurses-compatible UI declarations and Linux thermal sysfs behavior.

## Integration Points
Every requested TMON source file includes or relies on this header. Sysfs integration is represented by `THERMAL_SYSFS`, `CDEV`, `TZONE`, `sysfs_set_ulong()`, `probe_thermal_sysfs()`, `update_thermal_data()`, and `zone_instance_to_index()`. UI integration is represented by window/rendering functions and the `dialogue_on`/`input_lock` shared state. PID integration is represented by `pid_params` and controller APIs.

## Risks
The fixed topology and name limits can truncate or reject systems with more zones, trips, or cooling devices than expected. `trip_binding[MAX_NR_CDEV]` assumes cooling-device instance IDs are suitable indexes; sparse or high sysfs instance IDs can be risky unless sysfs code remaps them. Many globals are mutable across threads and only partly guarded by `input_lock`.

## Test/Build Signals
Compilation validates that all modules agree on structure layouts and declarations. Runtime signals include successful sysfs probe, sane TUI layout for discovered `ptdata`, PID output bounds from `LIMIT_HIGH` and `LIMIT_LOW`, and correct cleanup/restoration through declared sysfs and UI functions.
