# Research: sources/linux/net/vmw_vsock/diag.c

## Purpose
`diag.c` implements the PF_VSOCK sock_diag monitoring interface used by tools such as `ss`. It dumps vsock socket metadata over `NETLINK_SOCK_DIAG`.

## Important APIs/Data Structures
- `sk_diag_fill()`: serializes one socket into `struct vsock_diag_msg`.
- `vsock_diag_dump()`: iterates bound and connected vsock socket tables with dump cursor state in `netlink_callback->args`.
- `vsock_diag_handler_dump()`: validates dump requests and starts a netlink dump.
- `vsock_diag_handler`: registers the AF_VSOCK sock_diag family handler.
- External tables and lock: `vsock_bind_table`, `vsock_connected_table`, `vsock_table_lock`, and `__vsock_in_bound_table()` from the vsock core.

## Control Flow
On module load, `sock_diag_register()` installs the handler. A dump request with `NLM_F_DUMP` enters `vsock_diag_dump()`, which first scans the bind table, then the connected table. It filters sockets by network namespace and requested state mask, skips connected sockets already represented in the bound table, and stores table/bucket/index cursor state so netlink can resume across skb size limits. Each selected socket is encoded with family, type, state, shutdown, local and remote CID/port, inode, and cookie.

## Dependencies
This file depends on Linux sock_diag/netlink infrastructure, UAPI `linux/vm_sockets_diag.h`, and internal AF_VSOCK core lookup tables. It intentionally avoids taking per-socket locks while holding `vsock_table_lock` because the documented lock order is socket lock before table lock.

## Integration Points
The handler is selected by userspace `NETLINK_SOCK_DIAG` requests for `AF_VSOCK`. It depends on `af_vsock.c` maintaining socket list membership and on `Kconfig`/`Makefile` building it when `CONFIG_VSOCKETS_DIAG` is enabled.

## Risks
The main risk is observability drift: because `sk_lock` is not taken, state fields can be slightly stale, but socket lifetime is protected by `vsock_table_lock`. Cursor accounting must stay correct when filtering sockets or dumps can skip/duplicate entries. New vsock tables or states would need matching diagnostics logic.

## Test/Build Signals
Build signals include `vsock_diag.o` compiling when `CONFIG_VSOCKETS_DIAG` is set and resolving core table symbols. Runtime signals include `ss` or direct sock_diag requests listing bound, listening, connecting, and established vsock sockets with correct namespace filtering and no duplicate entries for connected sockets.
