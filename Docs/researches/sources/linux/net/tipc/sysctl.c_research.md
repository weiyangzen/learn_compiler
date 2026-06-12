# Research: sources/linux/net/tipc/sysctl.c

## Purpose

`sysctl.c` registers TIPC sysctl knobs under `net/tipc`. These controls expose receive memory sizing, name-table timeout, trace socket filtering, broadcast retransmission policy, and optional crypto settings.

## Important APIs/Data Structures

- `tipc_ctl_hdr` stores the registration handle returned by `register_net_sysctl()`.
- `tipc_table[]` describes proc entries:
  - `tipc_rmem` maps to `sysctl_tipc_rmem`.
  - `named_timeout` maps to `sysctl_tipc_named_timeout`.
  - `sk_filter` maps to `sysctl_tipc_sk_filter`.
  - `max_tfms` and `key_exchange_enabled` are present under `CONFIG_TIPC_CRYPTO`.
  - `bc_retruni` maps to `sysctl_tipc_bc_retruni`.
- `tipc_register_sysctl()` registers the table.
- `tipc_unregister_sysctl()` unregisters it.

## Control Flow

During TIPC subsystem initialization, `tipc_register_sysctl()` registers `tipc_table` under the initial network namespace at `net/tipc`. If registration fails, it returns `-ENOMEM`. During teardown, `tipc_unregister_sysctl()` unregisters the saved table header.

Each sysctl entry delegates parsing and bounds checking to standard handlers such as `proc_dointvec_minmax` or `proc_doulongvec_minmax`, with minimum and maximum pointers supplied where needed.

## Dependencies

- `core.h` supplies base TIPC sysctl variables.
- `trace.h` supplies `sysctl_tipc_sk_filter`.
- `crypto.h` supplies optional crypto sysctl variables under `CONFIG_TIPC_CRYPTO`.
- `bcast.h` supplies broadcast retransmission sysctl state.
- `<linux/sysctl.h>` supplies registration and proc handler APIs.

## Integration Points

- `socket.c` reads `sysctl_tipc_rmem` for default receive buffer sizing.
- `socket.c` and trace events use `sysctl_tipc_sk_filter` to decide which sockets are traced.
- TIPC name-table, crypto, and broadcast logic consume the remaining sysctl variables.

## Risks

- Registration is only under `init_net`; per-network-namespace semantics are not provided by this file.
- Incorrect min/max constraints could allow invalid runtime values that affect memory pressure, crypto behavior, or broadcast retransmission.
- Teardown assumes `tipc_ctl_hdr` was initialized by successful registration.

## Test/Build Signals

- Build signals include successful compilation with and without `CONFIG_TIPC_CRYPTO`.
- Runtime validation is observing `/proc/sys/net/tipc/*` entries after TIPC init and confirming they disappear on teardown.
- Changing `sk_filter` should affect socket trace filtering, and changing `tipc_rmem` should affect newly created socket receive-buffer defaults.
