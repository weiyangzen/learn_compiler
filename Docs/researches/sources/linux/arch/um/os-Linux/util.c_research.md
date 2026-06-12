# Research: sources/linux/arch/um/os-Linux/util.c

## Purpose
- Provides assorted host utility helpers for terminal mode, host info, random bytes, logging, and crash/core behavior.

## Important APIs/Data Structures
- Notable file-scope state: `static int quiet_info;`.

## Control Flow
- Utility functions are mostly thin wrappers, but logging paths respect the `quiet` boot parameter and `os_dump_core()` deliberately resets handlers before aborting for a host-visible core file.

## Dependencies
- Direct includes reference: `<stdarg.h>`, `<stdio.h>`, `<stdlib.h>`, `<unistd.h>`, `<errno.h>`, `<signal.h>`, `<string.h>`, `<termios.h>`, ....
- This file depends on host Linux syscalls and libc-visible ABI headers because it implements UML's host adaptation layer.

## Integration Points
- The file is a glue layer in UML, so its value is mostly at subsystem boundaries rather than as a standalone algorithm.

## Risks
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.

## Test/Build Signals
- The file is 209 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
