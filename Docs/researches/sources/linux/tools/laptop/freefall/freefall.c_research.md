# Research: sources/linux/tools/laptop/freefall/freefall.c

## Purpose
`freefall.c` implements a daemon for HP/DELL free-fall sensors that parks disk heads when `/dev/freefall` reports movement and unparks them after an alarm.

## Important APIs/Data Structures
Global state includes `noled`, `unload_heads_path`, `device_path`, and `app_name`. Functions include `set_unload_heads_path()`, `valid_disk()`, `write_int()`, `set_led()`, `protect()`, placeholder power/lid checks, and `ignore_me()`. Runtime interfaces are `/dev/freefall`, `/sys/block/<dev>/device/unload_heads`, `/sys/class/leds/hp::hddprotect/brightness`, syslog, realtime scheduling, `mlockall`, and `alarm`.

## Control Flow
`main()` resolves the disk path, validates the unload_heads sysfs file, opens `/dev/freefall`, detects LED availability, daemonizes, enables syslog, attempts realtime scheduling and memory locking, then loops reading sensor events. On each event it parks heads for 21 seconds, turns on the LED, and sets a short alarm; the SIGALRM handler unparks heads and clears the LED.

## Dependencies
It depends on POSIX/Linux APIs including sysfs, device nodes, `daemon`, `sched_setscheduler`, `mlockall`, signals, syslog, and file I/O.

## Integration Points
It integrates with laptop accelerometer/free-fall kernel drivers, libata `unload_heads` sysfs support, and optional HP disk-protection LED class devices.

## Risks
The `if (1 || on_ac() || lid_open())` condition forces the short two-second alarm and makes the power/lid helpers effectively dead placeholders. Path buffers are fixed-size and rely on truncation-safe usage. Realtime scheduling and memory locking failures are ignored, which can reduce responsiveness without notice.

## Test/Build Signals
Build with the local Makefile. Runtime validation requires `/dev/freefall` and a disk exposing `unload_heads`; useful signals are syslog park/unpark messages, sysfs writes, LED behavior, and graceful exit on read errors.
