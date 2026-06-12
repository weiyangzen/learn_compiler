# Research: sources/linux/tools/laptop/dslm/dslm.c

## Purpose
`dslm.c` implements a Simple Disk Sleep Monitor that periodically queries an IDE disk power mode and reports time spent active, sleeping, or unknown until interrupted.

## Important APIs/Data Structures
Important functions are `check_powermode()`, `state_name()`, `myctime()`, `measure()`, `ender()`, `usage()`, and `main()`. It uses `HDIO_DRIVE_CMD` with `WIN_CHECKPOWERMODE1` and `WIN_CHECKPOWERMODE2`, global `endit` for signal termination, and simple `time_t` counters for state accounting.

## Control Flow
`main()` parses either `<disk>` or `-w <time> <disk>` style arguments, opens the disk, optionally sleeps for settle time, installs a SIGINT handler, and calls `measure()`. `measure()` samples once per second, records state transitions, accumulates elapsed time by previous state, and prints a final summary after SIGINT.

## Dependencies
It depends on libc/POSIX calls (`open`, `sleep`, `time`, `signal`, `ioctl`) and Linux IDE header `<linux/hdreg.h>`.

## Integration Points
It integrates with block device nodes such as `/dev/sdX` or older IDE-style devices that accept `HDIO_DRIVE_CMD`. The Makefile builds it as a laptop power diagnostic tool.

## Risks
The open check uses `if (!(fd = open(...)))`, which treats file descriptor `0` as failure and negative errors as success; this is a correctness risk. The code modifies the static buffer returned by `ctime()`. The ioctl is legacy and may not work on many modern disks or require privileges.

## Test/Build Signals
Build with the local Makefile. Runtime testing requires a suitable disk device and permissions; expected signals are initial state reporting, transition logs, and a summary after SIGINT.
