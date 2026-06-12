# Research: sources/linux/tools/thermal/thermometer/thermometer.c

## Purpose
This file implements `thermometer`, a sysfs-based thermal-zone sampler. It selects zones by regex configuration, periodically reads temperatures, writes timestamped capture files, and can run a child command during the capture window.

## Important APIs/Data Structures
Important structures are `struct options`, `struct tz_regex`, `struct configuration`, `struct tz`, and `struct thermometer`. Key functions include `configuration_init()`, `thermometer_init()`, `thermometer_add_tz()`, `timer_temperature_callback()`, `thermometer_start()`, `thermometer_execute()`, `thermometer_wait()`, and `thermometer_stop()`.

## Control Flow
`main()` parses options, initializes logging, loads config or a default wildcard, initializes uptime conversion, scans `/sys/class/thermal` for matching thermal zones, starts one timerfd per zone, optionally forks/execs a command, then runs the mainloop until duration expiry, signal, or child exit. Each timer callback reads the zone `temp` file and appends uptime milliseconds plus temperature to the output file.

## Dependencies
It depends on thermal sysfs (`/sys/class/thermal`), libconfig, POSIX regex, timerfd, signalfd, fork/exec, waitpid, and `thermal-tools.h` logging/mainloop/uptime helpers.

## Integration Points
Built by the thermometer Makefile. It shares the support library with thermal-engine but reads sysfs directly instead of using libthermal netlink APIs.

## Risks
Several path and postfix copies use `strcpy()`/`sprintf()`/`asprintf()` patterns with limited validation. Config parsing leaks libconfig resources on some error paths. Timer and output file descriptors are not fully closed except files in `thermometer_stop()`. The default config monitors every thermal zone at 250 ms, which can produce many files.

## Test/Build Signals
Build success requires libconfig and libthermal_tools. Runtime success is output files named after thermal zones containing a header and `timestamp(ms) temperature` rows until duration/signal/child exit.
