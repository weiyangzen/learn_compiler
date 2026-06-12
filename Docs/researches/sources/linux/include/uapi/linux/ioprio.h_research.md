# Research: sources/linux/include/uapi/linux/ioprio.h

## Purpose
`ioprio.h` defines the packed I/O priority value format used by the `ioprio_get()` and `ioprio_set()` system calls and by kernel I/O schedulers that honor per-task or per-context I/O priority.

## Important APIs/Data Structures
The key representation is a 16-bit priority value split into class bits, a 13-bit data region, a 3-bit priority level, and a 10-bit optional hint field. Macros such as `IOPRIO_PRIO_CLASS`, `IOPRIO_PRIO_DATA`, `IOPRIO_PRIO_LEVEL`, and `IOPRIO_PRIO_HINT` decode these fields. `ioprio_value()` validates class, level, and hint ranges and returns `IOPRIO_CLASS_INVALID` on bad input. Priority classes include `NONE`, `RT`, `BE`, `IDLE`, and `INVALID`.

## Control Flow
User space builds a priority with `IOPRIO_PRIO_VALUE` or `IOPRIO_PRIO_VALUE_HINT`, passes it to `ioprio_set()`, and later decodes a returned value from `ioprio_get()`. The scheduler or block layer interprets class first, then class-specific level, and may additionally pass hints such as device command duration limits to capable hardware.

## Dependencies
The header includes `<linux/stddef.h>` and `<linux/types.h>`. It relies on `__always_inline` and UAPI integer types but does not declare syscalls itself.

## Integration Points
The constants integrate with BFQ, mq-deadline, ATA NCQ priority handling, SCSI/ATA command duration limits, and tools such as `ionice` that configure process, process-group, or user I/O priority.

## Risks
The packed format is easy to misuse if callers hand-code shifts or ignore the hint bits. Invalid priorities are represented as a special class rather than an errno. Hints are advisory and depend on kernel configuration, scheduler, and device support, so user-space tests must not assume universal behavioral effects.

## Test/Build Signals
Build signals are mostly header self-consistency checks around macro expansion and `ioprio_value()`. Runtime tests should cover valid and invalid class/level/hint construction, `ioprio_set()`/`ioprio_get()` round trips for `IOPRIO_WHO_PROCESS`, and graceful behavior on systems whose active scheduler ignores hints.
