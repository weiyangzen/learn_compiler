# Research: sources/linux/net/appletalk/sysctl_net_atalk.c

## Purpose
`sysctl_net_atalk.c` exposes AppleTalk AARP timing and retry tunables through sysctl.

## Important APIs and Data Structures
`atalk_table` defines four proc/sysctl entries: `aarp-expiry-time`, `aarp-tick-time`, `aarp-retransmit-limit`, and `aarp-resolve-time`. The first, second, and fourth use `proc_dointvec_jiffies`; retransmit limit uses `proc_dointvec`.

The public entry points are `atalk_register_sysctl()` and `atalk_unregister_sysctl()`.

## Control Flow
Registration calls `register_net_sysctl(&init_net, "net/appletalk", atalk_table)` and stores the returned header. Unregistration passes that header to `unregister_net_sysctl_table()`.

## Dependencies
The file depends on `CONFIG_SYSCTL`, init-net sysctl registration, and global AARP tunable variables defined in `aarp.c`.

## Integration Points
`ddp.c` calls `atalk_register_sysctl()` during AppleTalk module initialization and `atalk_unregister_sysctl()` during module exit when sysctl support is compiled. The exposed variables directly affect AARP timers, retransmits, expiry, and queued-packet resolution.

## Risks
The tunables are global and init-net-only. There is no range validation in this table, so extreme values can distort timer behavior, retries, or expiry semantics.

## Test and Build Signals
Build signals require `CONFIG_ATALK` and `CONFIG_SYSCTL`. Runtime signals include `/proc/sys/net/appletalk/*` files appearing after module load, writes updating AARP behavior, and clean removal on module unload.
