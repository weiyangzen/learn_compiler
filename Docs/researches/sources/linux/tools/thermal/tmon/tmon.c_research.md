# Research: sources/linux/tools/thermal/tmon/tmon.c

## Purpose
This file is the main entry point for TMON, the thermal monitor tool. It parses command-line options, requires root privileges, initializes syslog, curses UI, thermal sysfs discovery, logging, and the PID controller, then runs the periodic monitor/control loop until a signal or UI request exits the program.

## Important APIs/Data Structures
Key exported globals include `ticktime`, `no_control`, `time_elapsed`, `target_temp_user`, `dialogue_on`, `tmon_exit`, `tmon_log`, `ctrl_cdev`, `target_thermal_zone`, `event_tid`, and `input_lock`. Important local APIs are `usage()`, `version()`, `tmon_cleanup()`, `tmon_sig_handler()`, `start_syslog()`, `prepare_logging()`, and `start_daemon_mode()`.

## Control Flow
`main()` rejects non-root users, parses `-c`, `-d`, `-t`, `-T`, `-l`, `-h`, `-v`, `-g`, and `-z`, initializes `input_lock`, starts syslog, installs SIGINT/SIGTERM handlers, probes thermal sysfs, initializes the TUI windows, logs initial thermal topology when requested, starts controller state, and spawns `handle_tui_events()` as a thread. The main loop sleeps `ticktime`, refreshes sensor/device/control windows, updates `time_elapsed`, calls `controller_handler()` with the selected thermal-zone temperature, stores PID output in `trec[0].pid_out_pct`, and exits through `tmon_cleanup()`.

## Dependencies
The file depends on pthreads, ncurses, syslog, signals, stat checks, and the TMON APIs declared in `tmon.h`. Functional dependencies are implemented by sibling files: sysfs probing and thermal data updates, PID control, and TUI rendering/input.

## Integration Points
It coordinates shared state consumed by `tui.c`, PID code, and sysfs code. `prepare_logging()` reads `ptdata` and writes `TMON_LOG_FILE`; the control loop uses `trec`, `zone_instance_to_index()`, `update_thermal_data()`, and `set_ctrl_state()`.

## Risks
`tmon_cleanup()` calls curses functions even when daemon mode disabled the UI, relying on `close_windows()` guards but still touching `stdscr`. The `SIGKILL` branch is unreachable because SIGKILL cannot be caught. `strncpy(ctrl_cdev, optarg, CDEV_NAME_SIZE)` may omit a trailing NUL for long device names. The main loop indexes `trec[0].temp[target_tz_index]` after defaulting `target_thermal_zone`, but it does not recompute `target_tz_index`; if `zone_instance_to_index()` returned negative, this can use a bad index.

## Test/Build Signals
Build requires the TMON Makefile dependencies, ncurses/panel, pthreads, and root runtime access to `/sys/class/thermal`. Useful runtime checks are `tmon -h`, `tmon -v`, root-only startup failure, log-file symlink/ownership rejection, SIGINT cleanup, and daemon startup behavior.
