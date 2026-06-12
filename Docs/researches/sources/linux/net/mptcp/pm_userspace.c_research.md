# Research: sources/linux/net/mptcp/pm_userspace.c

## Purpose

`pm_userspace.c` implements the per-connection userspace path-manager backend. It lets a userspace daemon, addressed by MPTCP token through generic netlink, announce or remove local addresses, create or destroy subflows, change backup priority, and inspect the userspace-managed local-address list.

## Important APIs and Data Structures

- `msk->pm.userspace_pm_local_addr_list` stores `struct mptcp_pm_addr_entry` objects owned by one `struct mptcp_sock`.
- `mptcp_userspace_pm_free_local_addr_list()` releases that per-socket address list.
- `mptcp_userspace_pm_get_local_id()` assigns or reuses local address IDs for userspace PM.
- `mptcp_pm_nl_announce_doit()`, `mptcp_pm_nl_remove_doit()`, `mptcp_pm_nl_subflow_create_doit()`, and `mptcp_pm_nl_subflow_destroy_doit()` are netlink command handlers.
- `mptcp_userspace_pm_set_flags()` sends MP_PRIO updates and updates local backup flags.
- `mptcp_userspace_pm_dump_addr()` and `mptcp_userspace_pm_get_addr()` expose per-socket addresses to netlink GET/DUMP operations.
- `mptcp_pm_userspace` registers the `"userspace"` PM ops object through `mptcp_pm_userspace_register()`.

## Control Flow

Every token-scoped command first calls `mptcp_userspace_pm_get_sock()`, which validates `MPTCP_PM_ATTR_TOKEN`, resolves it through `mptcp_token_get_sock()`, and rejects sockets that are not using `MPTCP_PM_TYPE_USERSPACE`.

Address insertion flows through `mptcp_userspace_pm_append_new_local_addr()`. It scans existing entries under `msk->pm.lock`, rejects conflicting address/ID combinations, optionally reuses or auto-assigns an ID, allocates the stored entry from socket memory, appends it to the list, and increments `local_addr_used`.

Announce validates an explicit nonzero ID and `MPTCP_PM_ADDR_FLAG_SIGNAL`, stores the address, queues it on the announcement list with `mptcp_pm_alloc_anno_list()`, marks it signaled, calls `mptcp_pm_announce_addr()`, and requests an ACK.

Remove handles ID 0 specially by searching subflows with local ID 0 and sending RM_ADDR. For other IDs it removes the matching list entry, invokes `mptcp_pm_remove_addr_entry()` to remove announcement/subflow-visible state, then frees the entry with RCU-aware freeing and socket memory accounting adjustment.

Subflow creation parses local and remote addresses, rejects local `SIGNAL` flags, forces `SUBFLOW`, validates address-family compatibility, stores the local entry, then calls `__mptcp_subflow_connect()`. On failure it removes the stored local address; on success it increments `extra_subflows`.

Subflow destruction parses local/remote addresses, normalizes IPv4-mapped IPv6 cases under IPv6 builds, requires both ports, locates the matching TCP subflow, deletes local userspace PM state, shuts the subflow down, closes it, and records `MPTCP_MIB_RMSUBFLOW`.

## Dependencies

This file includes `protocol.h`, `mib.h`, and `mptcp_pm_gen.h`. It relies on address parsing from `pm_netlink.c`, token lookup, PM helpers for announcement/removal/priority, subflow creation and shutdown helpers, and core list/lock conventions from `struct mptcp_sock`.

The code assumes callers from netlink command handlers and uses `GENL_REQ_ATTR_CHECK`, extack messages, `lock_sock()`, `spin_lock_bh(&msk->pm.lock)`, and socket memory allocation helpers such as `sock_kmemdup()` and `sock_kfree_s()`.

## Integration Points

- Netlink frontend: handlers are referenced by generated netlink ops and selected from `pm_netlink.c` when a token is present.
- Core MPTCP protocol: `__mptcp_subflow_connect()`, `mptcp_subflow_shutdown()`, and `mptcp_close_ssk()` integrate userspace decisions with real TCP subflow lifecycle.
- PM signaling: `mptcp_pm_announce_addr()`, `mptcp_pm_remove_addr()`, `mptcp_pm_mp_prio_send_ack()`, and announcement-list helpers translate userspace requests into MPTCP options.
- Diagnostics: GET/DUMP helpers feed the generic netlink address response path.

## Risks

- Address list entries are protected by `msk->pm.lock`, but some helper calls after list deletion operate outside that lock. The existing code relies on careful command serialization through the MPTCP socket lock.
- The delete helper notes a missing refcount for addresses used multiple times, such as fullmesh cases. That is an explicit lifecycle risk if userspace PM grows more reuse modes.
- ID assignment uses a bitmap built from current entries. Incorrect duplicate handling could cause ID reuse that confuses peer RM_ADDR semantics.
- Subflow destroy requires exact local/remote address and port matching, with special IPv4-mapped IPv6 normalization. Missed normalization cases can make valid destroy requests fail.

## Test and Build Signals

- Build signals include successful references to `mptcp_pm_parse_entry()`, `mptcp_pm_parse_addr()`, generated netlink attributes, and userspace PM registration.
- Runtime tests should exercise userspace PM selection, invalid token rejection, announce/remove, ID 0 removal, subflow create/destroy, duplicate address/ID handling, backup flag updates, and address GET/DUMP.
- MPTCP selftests that drive `pm_nl_ctl` or an equivalent userspace PM daemon are the strongest integration signal.
