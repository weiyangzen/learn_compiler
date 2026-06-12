# Research: sources/linux/net/rxrpc/sysctl.c

## Purpose
This file publishes tunable RxRPC operating parameters under `/proc/sys/net/rxrpc`. It lets administrators adjust acknowledgement timing, connection expiry, receive window/MTU behavior, backlog limits, and optional receive-delay injection.

## Important APIs/Data Structures
- `rxrpc_sysctl_table[]` defines the sysctl entries, bounds, modes, and handlers.
- `rxrpc_sysctl_init()` registers the table for `init_net`.
- `rxrpc_sysctl_exit()` unregisters the table.
- Tuned globals include `rxrpc_soft_ack_delay`, `rxrpc_idle_ack_delay`, `rxrpc_conn_idle_client_expiry`, `rxrpc_max_backlog`, `rxrpc_rx_window_size`, `rxrpc_rx_mtu`, and `rxrpc_rx_jumbo_max`.

## Control Flow
Initialization calls `register_net_sysctl(&init_net, "net/rxrpc", rxrpc_sysctl_table)` and returns `-ENOMEM` if registration fails. Exit unregisters the saved table header when present. Individual sysctl handlers enforce min/max constraints and, for jiffy-backed values, convert milliseconds through `proc_doulongvec_ms_jiffies_minmax`.

## Dependencies
The code depends on Linux sysctl infrastructure, AF_RXRPC global tunables, jiffy limits, and optional `CONFIG_AF_RXRPC_INJECT_RX_DELAY`.

## Integration Points
The table is installed by RxRPC subsystem initialization and read by operational paths elsewhere in RxRPC. It exposes kernel defaults to userspace without per-network-namespace registration.

## Risks
Incorrect bounds can destabilize timing, backlog, or packet-size behavior. Because registration targets `init_net`, namespace-specific tuning is not represented here. Optional injection settings must stay guarded by the matching Kconfig symbol.

## Test/Build Signals
Build with AF_RXRPC should produce the sysctl table. Runtime checks include presence of `/proc/sys/net/rxrpc/*`, min/max rejection, millisecond-to-jiffy conversion, and clean unregister during module/subsystem exit.
