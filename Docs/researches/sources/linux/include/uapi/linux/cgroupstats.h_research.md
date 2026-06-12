# Research: sources/linux/include/uapi/linux/cgroupstats.h

## Purpose
This header defines the taskstats-based userspace ABI for exporting per-cgroup task-state counts.

## Important APIs/Data Structures
`struct cgroupstats` reports five 64-bit counters: sleeping, running, stopped, uninterruptible, and I/O-waiting tasks. Command enums reserve `CGROUPSTATS_CMD_GET` for userspace requests, `CGROUPSTATS_CMD_NEW` for kernel events, `CGROUPSTATS_TYPE_CGROUP_STATS` for payload typing, and `CGROUPSTATS_CMD_ATTR_FD` for identifying a cgroup by file descriptor.

## Control Flow
Userspace sends a generic-netlink taskstats request using the cgroupstats command and an FD attribute. The kernel responds with a cgroupstats payload containing task-state counters derived from current tasks.

## Dependencies
The file depends on fixed-width Linux types and `linux/taskstats.h`; its command numbering starts after `__TASKSTATS_CMD_MAX`.

## Integration Points
It integrates with the taskstats generic-netlink family, cgroup-aware monitoring tools, and kernel cgroup/task accounting.

## Risks
New commands must be appended before the max sentinel to preserve ABI numbering. The counters are snapshots and task state interpretation can race with live task transitions.

## Test/Build Signals
Build signals include successful inclusion with taskstats headers. Runtime signals include valid generic-netlink replies for a cgroup FD and plausible counter changes under controlled sleeping, running, stopped, and I/O-wait workloads.
