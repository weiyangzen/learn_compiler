# Research: sources/linux/net/rds/sysctl.c

## Purpose
This file registers global RDS sysctl tunables under `net/rds`. These tunables control reconnect backoff, ACK pacing thresholds, and whether RDS ping behavior is enabled.

## Important APIs and Data Structures
- `rds_sysctl_reconnect_min_jiffies` and `rds_sysctl_reconnect_max_jiffies` bound reconnect retry delays.
- `rds_sysctl_max_unacked_packets` and `rds_sysctl_max_unacked_bytes` determine when senders request ACKs.
- `rds_sysctl_ping_enable` exposes a runtime ping toggle.
- `rds_sysctl_rds_table[]` describes the sysctl entries and their handlers.
- `rds_sysctl_init()` registers `net/rds`; `rds_sysctl_exit()` unregisters it.

## Control Flow
Initialization converts the minimum reconnect delay to jiffies, sets the exported minimum value, and registers the sysctl table in `init_net`. The reconnect delay entries use millisecond-to-jiffies min/max handlers so userspace writes are clamped against the configured bounds. Packet, byte, and ping fields use integer handlers. Exit simply unregisters the saved table header.

## Dependencies
The file depends on Linux sysctl/proc APIs and RDS declarations in `rds.h`. The reconnect values are consumed by worker logic in `threads.c`, while unacked thresholds are consumed by `send.c`.

## Integration Points
`rds_queue_reconnect()` uses the reconnect jiffies values for exponential backoff. `rds_send_path_reset()` and `rds_send_xmit()` use the unacked packet and byte thresholds to reset ACK budgets and mark messages `RDS_MSG_ACK_REQUIRED`. Other RDS paths can consult `rds_sysctl_ping_enable` before ping behavior.

## Risks
The table is registered only in `init_net`, so namespace expectations must match the rest of the RDS implementation. Bad sysctl values can alter reconnection pressure or ACK frequency significantly; only reconnect values have explicit min/max coupling in this file. Consumers read globals without additional locking, so updates are live and approximate.

## Test and Build Signals
Build signals are references to `register_net_sysctl()`, `proc_doulongvec_ms_jiffies_minmax`, and exported globals. Runtime signals include visible `/proc/sys/net/rds/*` entries, writable reconnect and ACK thresholds, and changed reconnect or ACK-request behavior under traffic.
