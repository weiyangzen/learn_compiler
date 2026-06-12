# Research: sources/linux/net/can/proc.c

## Purpose
Provides `/proc/net/can` diagnostics for the PF_CAN core. It exposes packet statistics, reset control, and receive-filter lists per network namespace and per CAN netdevice.

## Important APIs and Data Structures
The file operates on `net->can.pkg_stats`, `net->can.rcv_lists_stats`, `net->can.rx_alldev_list`, and per-device `struct can_dev_rcv_lists`. Exported functions are `can_stat_update()`, `can_init_proc()`, and `can_remove_proc()`. Proc entries include `stats`, `reset_stats`, and receive-list views for all, filtered, inverse, SFF, EFF, and error lists.

## Control Flow
`can_stat_update()` runs from `net->can.stattimer`, snapshots atomic counters, computes total/current/max rates, handles reset and overflow conditions, clears deltas, and reschedules itself. Proc show callbacks render stats or traverse RCU-protected receiver lists. Reading `reset_stats` sets a global reset flag and either schedules or performs stat reset depending on timer mode. Init creates the directory and all single-open entries; remove tears them down.

## Dependencies
Depends on procfs, seq_file, RCU netdevice iteration, CAN core receiver-list types from `linux/can/can-ml.h`, and local `af_can.h` naming helpers.

## Integration Points
The PF_CAN namespace setup calls `can_init_proc()`, and namespace teardown calls `can_remove_proc()`. CAN receive registration code updates the lists and counters displayed here.

## Risks
`user_reset` is file-global rather than per-netns, so concurrent namespace reads can interact. Receiver list dumps rely on RCU and pointer printing with `%pK`; callers must keep list updates RCU-safe. Rate calculations guard against jiffies and counter overflow, but stats are approximate snapshots of atomics.

## Test/Build Signals
Requires procfs-enabled CAN core builds. Exercise by registering raw/BCM/J1939 filters, reading every `/proc/net/can/*` file, triggering `reset_stats`, running with stat timer enabled and disabled, and checking namespace isolation and netdevice add/remove behavior.
