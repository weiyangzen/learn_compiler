# Research: sources/linux/include/net/netprio_cgroup.h

## Purpose
Defines cgroup net priority mapping helpers that associate sockets with the current task's net_prio cgroup id when cgroup net priority is enabled.

## Important APIs/Data Structures
With `CONFIG_CGROUP_NET_PRIO`, `struct netprio_map` stores an RCU head, map length, and flexible priority map. `task_netprioidx()` reads the task's net_prio css id under RCU. `sock_update_netprioidx()` skips interrupt context and stores the current task's priority index into socket cgroup data. Disabled builds return index zero and make socket updates a no-op.

## Control Flow
Socket setup or update paths call `sock_update_netprioidx()` in process context. The helper reads the current task cgroup id and writes it into the socket's cgroup metadata for later priority lookup.

## Dependencies
Depends on cgroup core, RCU, hardirq context detection, socket cgroup data helpers, and `CONFIG_CGROUP_NET_PRIO`.

## Integration Points
Connects cgroup net_prio controller state to socket metadata used by networking priority classification.

## Risks
The helper intentionally avoids interrupt context. Disabled stubs silently assign no priority index, so callers must not assume net_prio is active. RCU protects css lookup but not arbitrary later use of css pointers.

## Test/Build Signals
Runtime signals include sockets receiving the current task cgroup priority index when enabled and index zero/no-op behavior when disabled.
