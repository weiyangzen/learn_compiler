# Research: sources/linux/net/x25/sysctl_net_x25.c

## Purpose

`sysctl_net_x25.c` exposes X.25 protocol timers and forwarding state through `/proc/sys/net/x25` when sysctl support is enabled.

## Important APIs/Data Structures

- `x25_table[]` defines sysctl entries for restart, call, reset, clear, acknowledgement holdback, and forwarding.
- `min_timer[]` and `max_timer[]` bound timer values to 1 through 300 seconds in jiffies.
- `x25_register_sysctl()` registers the table under `net/x25`.
- `x25_unregister_sysctl()` unregisters it.

## Control Flow

Module init in `af_x25.c` calls `x25_register_sysctl()`. Each timer entry uses `proc_dointvec_minmax`, so writes are range-checked. The forwarding flag uses `proc_dointvec`. Module exit unregisters the table.

## Dependencies

The file depends on sysctl infrastructure, `init_net`, and the global variables defined in `af_x25.c`.

## Integration Points

New sockets copy default timer values from these globals during creation. Link neighbours copy the restart request timeout into `nb->t20`. `x25_rx_call_request()` reads `sysctl_x25_forward` to decide whether unmatched calls may be forwarded.

## Risks

Changing sysctl values affects new sockets and some newly created neighbours, not necessarily all existing state. The forwarding flag is unbounded integer state rather than a strict boolean. Timer values are stored in jiffies, so user-visible units depend on sysctl convention and HZ conversion.

## Test/Build Signals

Build depends on `CONFIG_SYSCTL`. Runtime checks include `/proc/sys/net/x25/*` presence, min/max enforcement for timer writes, forwarding toggles affecting unmatched call requests, and clean unregister on module unload.
