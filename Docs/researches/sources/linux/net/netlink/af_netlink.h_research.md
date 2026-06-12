# Research: sources/linux/net/netlink/af_netlink.h

## Purpose
`af_netlink.h` defines private AF_NETLINK state shared by the netlink core, diagnostics, and generic netlink synchronization code.

## Important APIs/data structures
- The netlink flag enum defines socket feature bits such as kernel socket, packet info, broadcast send errors, no-ENOBUFS receive mode, all-network-namespace listening, capped ACKs, extended ACKs, and strict checks.
- `NLGRPSZ()` and `NLGRPLONGS()` compute storage for multicast group bitmaps.
- `struct netlink_sock` embeds `struct sock` first and adds port IDs, destination addressing, subscription state, group bitmap, dump callback state, callback mutex, protocol callbacks, module pointer, rhashtable node, and RCU head.
- `nlk_sk()` converts `struct sock *` to `struct netlink_sock *`; `nlk_test_bit()` tests a named netlink flag.
- `struct netlink_table` stores per-protocol rhashtable, multicast listener list/bitmap, group count, callbacks, module, and registration count.

## Control flow
This header has no runtime control flow. It fixes the memory layout and helper macros used when netlink sockets are allocated, looked up, diagnosed, subscribed, released, and dispatched.

## Dependencies
It depends on Linux rhashtable, atomic types, and core socket definitions from `<net/sock.h>`. It declares `nl_table` and `nl_table_lock`, which are owned by `af_netlink.c` and consumed by related netlink code.

## Integration points
`af_netlink.c` owns the structures and helpers at runtime. `diag.c` uses `struct netlink_sock`, `struct netlink_table`, `nlk_sk()`, and group-size macros to dump socket diagnostics. `genetlink.c` indirectly relies on release and group-management fields installed into `struct netlink_table`.

## Risks
`struct netlink_sock` requires `struct sock` to remain the first member for casting. Any flag, callback, or lifetime-field change affects multiple netlink subsystems. Group bitmap sizing must stay aligned with how multicast listener storage is allocated and copied.

## Test/build signals
Successful builds of `af_netlink.c`, `diag.c`, and `genetlink.c` validate the private API shape. Runtime signals include correct diagnostic flags, multicast group dumps, socket release callbacks, and absence of layout/cast failures.
