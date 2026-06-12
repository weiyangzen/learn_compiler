# Research: sources/linux/net/llc/sysctl_net_llc.c

## Purpose
`sysctl_net_llc.c` exposes LLC runtime tuning through sysctl. It registers writable jiffies-based timeout controls for LLC2 acknowledgement, busy, poll, and reject timers, plus an empty station sysctl directory.

## Important APIs/data structures
- `llc2_timeout_table` contains `ack`, `busy`, `p`, and `rej` entries mapped to the `sysctl_llc2_*_timeout` globals from `llc_conn.c`.
- Each timeout entry uses `proc_dointvec_jiffies` and mode `0644`.
- `llc2_timeout_header` and `llc_station_header` hold registered sysctl table handles.
- `llc_sysctl_init()` registers `net/llc/llc2/timeout` and `net/llc/station`.
- `llc_sysctl_exit()` unregisters any registered tables and clears handles.

## Control flow
Initialization registers the LLC2 timeout table first, then creates an empty station sysctl directory. If either registration fails, it calls the exit routine for partial cleanup and reports `-ENOMEM`. Exit checks each stored header and unregisters it once.

## Dependencies
The file depends on kernel sysctl APIs, init annotations, network namespace root `init_net`, and timeout globals declared through `net/llc.h`.

## Integration points
`llc_conn.c` initializes each socket timer from the sysctl-backed timeout globals, so changes here affect newly initialized or action-reset timer expiration values depending on how action code reads the globals. LLC module init/exit must call these routines to expose and remove `/proc/sys/net/llc/...` controls.

## Risks
The sysctls are registered only for `init_net`, not per network namespace. Values are raw jiffies via `proc_dointvec_jiffies`, so user-visible units and bounds rely on the generic handler and no min/max validation is present in this table. Partial-registration cleanup must keep header pointers accurate to avoid double unregister.

## Test/build signals
Build signals include compatibility with current sysctl registration APIs and timeout global declarations. Runtime tests should cover sysctl directory creation, reading and writing each timeout, jiffies conversion, behavior after partial registration failure, and clean unregister on LLC teardown.
