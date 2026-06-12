# Research: sources/linux/tools/include/uapi/linux/taskstats.h

## Purpose
This header defines the generic-netlink taskstats ABI for exporting per-task and per-thread-group accounting data on demand or at task exit.

## Important APIs/Data Structures
`TASKSTATS_VERSION` identifies the append-only `struct taskstats` layout. The structure includes exit status, accounting flags, CPU timing, delay accounting, memory high-water marks, I/O accounting, context-switch counts, and versioned fields added over time. Generic netlink constants include command enums, attribute enums for pid/tgid registration and returned stats, `TASKSTATS_GENL_NAME`, and `TASKSTATS_GENL_VERSION`.

## Control Flow
There is no implementation here. Runtime flow is generic-netlink based: userspace requests stats for a pid/tgid or registers for exit notifications, and the kernel replies with nested taskstats attributes.

## Dependencies
It includes `<linux/types.h>` and `<linux/time_types.h>` for fixed-width counters and time structures.

## Integration Points
It is used by accounting tools, delay accounting utilities, container/process monitors, and generic-netlink clients that subscribe to task exit events.

## Risks
The struct is versioned and append-only; reordering fields or changing alignment would break older parsers. Consumers must inspect `version` and netlink attribute lengths rather than assuming the newest field set exists.

## Test/Build Signals
Build signals come from generic-netlink taskstats clients. Runtime validation includes pid/tgid query requests, listener registration/deregistration, and comparing returned counters with procfs or known workload behavior.
