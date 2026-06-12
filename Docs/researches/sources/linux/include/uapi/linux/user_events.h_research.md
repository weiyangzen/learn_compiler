# Research: sources/linux/include/uapi/linux/user_events.h

## Purpose
This header defines the userspace ABI for registering and unregistering trace events emitted by userspace through the Linux user_events facility.

## Important APIs/Data Structures
System name constants include `USER_EVENTS_SYSTEM`, `USER_EVENTS_MULTI_SYSTEM`, and `USER_EVENTS_PREFIX`. `DYN_LOC` builds dynamic location values. `enum user_reg_flag` defines persistent and multi-format registration flags. `struct user_reg` supplies registration inputs and returns a write index. `struct user_unreg` disables enable-bit updates. Ioctls `DIAG_IOCSREG`, `DIAG_IOCSDEL`, and `DIAG_IOCSUNREG` manage event lifecycle.

## Control Flow
Userspace registers an event by passing `user_reg` with enable-bit metadata and a name/format string. The kernel returns a write index and updates the enable address when tracing state changes. Userspace can delete event definitions or unregister enable-bit tracking.

## Dependencies
It includes `linux/types.h` and `linux/ioctl.h`.

## Integration Points
It integrates userspace tracing producers with ftrace/perf-style event consumers under the user_events systems.

## Risks
The registration structures are packed and contain userspace addresses. Callers must set `size`, reserved fields, and name/format pointers correctly, and must treat flags at or above `USER_EVENT_REG_MAX` as non-ABI.

## Test/Build Signals
Build signals include compiling user_events producers. Runtime signals include successful registration, enable-bit updates when tracing is enabled, event writes using the returned index, and clean unregister/delete behavior.
