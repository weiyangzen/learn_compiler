# Research: sources/linux/drivers/s390/cio/cio_debug.h

## Purpose
Provides shared debug feature declarations and logging macros for the s390 CIO subsystem. It also exposes the common CIO debugfs directory used by optional debug/control features.

## Important APIs/Data Structures
Declares `cio_debug_msg_id`, `cio_debug_trace_id`, `cio_debug_crw_id`, and `cio_debugfs_dir`. Macros `CIO_TRACE_EVENT`, `CIO_MSG_EVENT`, and `CIO_CRW_EVENT` wrap s390 debug feature calls. `CIO_HEX_EVENT()` records binary trace data.

## Control Flow
The header itself only expands logging calls. `cio.c` initializes the debug feature handles, and `cio_debugfs.c` initializes the debugfs directory. Other files call the macros during subchannel, channel-path, CHSC, and CRW operations.

## Dependencies
Depends on `<asm/debug.h>` and Linux debugfs types through users that include it. Correct operation depends on `cio_debug_init()` having registered debug areas before logging is heavily used.

## Integration Points
Used throughout `chp.c`, `chsc.c`, `cio.c`, `css.c`, `device.c`, and injection/debugfs files. `cio_inject.c` uses `cio_debugfs_dir` to create injection control files.

## Risks
The macros assume debug handles are valid; early or failed initialization can reduce observability or risk null debug calls depending on debug subsystem behavior. Format strings and event levels are spread across subsystem code, so noisy or missing logs can complicate machine-check diagnosis.

## Test/Build Signals
Build requires s390 debug feature support. Runtime signals include `/sys/kernel/debug/s390/cio`, registered `cio_msg`, `cio_trace`, and `cio_crw` debug areas, and visible events during CRW, CHSC, and subchannel operations.
