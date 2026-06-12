# Research: sources/linux/include/uapi/linux/cn_proc.h

## Purpose
This header defines process-event messages delivered over the kernel connector interface.

## Important APIs/Data Structures
`enum proc_cn_mcast_op` controls listen/ignore registration. `enum proc_cn_event` defines event bits for fork, exec, uid/gid changes, sid, ptrace, comm changes, nonzero exits, coredumps, and exits; `PROC_EVENT_ALL` combines supported events. `struct proc_input` carries subscription requests, and `struct proc_event` carries timestamped event payloads through a tagged union.

## Control Flow
Userspace sends a connector message with `PROC_CN_MCAST_LISTEN` and a desired event mask. The kernel emits `struct proc_event` records as process lifecycle events occur, with the `what` field selecting the union member.

## Dependencies
The header depends on Linux fixed-width types and kernel PID typedefs from the UAPI type environment. It is routed using connector IDs from `connector.h`.

## Integration Points
It integrates process monitors, audit-style tools, container supervisors, and the connector netlink transport.

## Risks
Event bits are ABI and must be mirrored in `PROC_EVENT_ALL`. Event delivery is asynchronous and may be lossy under consumer pressure. PID/TGID fields encode kernel/user process identity distinctions that consumers must handle correctly.

## Test/Build Signals
Build signals are connector consumers compiling against the structs. Runtime signals include receiving ack events and observing fork, exec, comm, coredump, and exit events with monotonic timestamps and correct PID/TGID mappings.
