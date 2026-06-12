# Research: sources/linux/net/mptcp/pm_kernel.c

## Purpose

`pm_kernel.c` implements the in-kernel MPTCP path manager. It stores per-net endpoint configuration, enforces endpoint and subflow limits, selects local/remote address combinations, handles generic-netlink endpoint commands, creates listener sockets for port endpoints, and performs kernel PM worker actions.

## Important APIs/Data Structures

- `struct pm_nl_pernet` stores endpoint list, endpoint counters, limits, next ID, ID bitmap, and a spinlock per network namespace.
- Exported limit getters include `mptcp_pm_get_endp_signal_max()`, `mptcp_pm_get_endp_subflow_max()`, `mptcp_pm_get_endp_laminar_max()`, `mptcp_pm_get_endp_fullmesh_max()`, `mptcp_pm_get_limit_add_addr_accepted()`, and `mptcp_pm_get_limit_extra_subflows()`.
- Endpoint lookup and selection helpers include `select_local_address()`, `select_signal_address()`, `fill_remote_addresses_vec()`, and `fill_local_addresses_vec()`.
- Netlink handlers include `mptcp_pm_nl_add_addr_doit()`, `mptcp_pm_nl_del_addr_doit()`, `mptcp_pm_nl_flush_addrs_doit()`, `mptcp_pm_nl_set_limits_doit()`, `mptcp_pm_nl_get_limits_doit()`, and `mptcp_pm_nl_set_flags()`.
- `__mptcp_pm_kernel_worker()` handles scheduled kernel PM events.
- `mptcp_pm_kernel_register()` registers per-net operations and the `"kernel"` PM implementation.

## Control Flow

Per-net init creates an empty endpoint list, sets default extra-subflow limit to two, initializes ID allocation state, and registers the kernel PM. Endpoint add parses a netlink endpoint, validates flag combinations, optionally creates a listening MPTCP socket for port-signaling endpoints, appends or replaces the endpoint under lock, updates counters/bitmaps, and iterates existing sockets to announce addresses or create subflows. Endpoint delete handles ID zero specially, otherwise removes the endpoint from the list, adjusts counters, iterates active sockets to send RM_ADDR and/or close subflows, waits for RCU, and releases endpoint resources.

Worker-side address selection first accounts for the initial MP_CAPABLE endpoint, then announces signal endpoints while ADD_ADDR capacity remains and creates outbound subflows while local endpoint and extra-subflow limits allow. Fullmesh endpoints combine each eligible local address with multiple remote addresses; laminar endpoints pick at most one local address not already used; C-flag handling allows a peer ADD_ADDR special case. Incoming ADD_ADDR from a peer is echoed, checked against existing subflows, assigned a default remote port when absent, paired with local addresses, and connected through `__mptcp_subflow_connect()`.

Limit set/get operations read and update per-net limits with bounds enforced by `MPTCP_PM_ADDR_MAX`. Flag changes update BACKUP/FULLMESH state and iterate existing sockets to send MP_PRIO or recreate fullmesh subflows.

## Dependencies

The file depends on net namespace generic storage, generated netlink declarations from `mptcp_pm_gen.h`, endpoint UAPI constants, MPTCP socket/subflow helpers from `protocol.h`, MIB counters, RCU list traversal, socket creation/listen/bind APIs, IPv4/IPv6 sockaddr conversion, and PM core helpers from `pm.c`.

## Integration Points

`pm.c` calls its exported limit getters, local-id/backup lookups, endpoint removal accounting, work-pending checks, and worker function. `mptcp_pm_gen.c` routes generic-netlink commands to handlers implemented here. User space configures endpoints and limits through the MPTCP PM netlink family. Existing MPTCP sockets are discovered through token-table iteration so endpoint changes apply to live connections.

## Risks

Endpoint counters, ID bitmaps, and per-socket available-ID bitmaps must remain synchronized across add, delete, flush, flag changes, and connection teardown. ID zero is special because it maps to each connection's initial subflow and is not accounted like normal endpoint IDs. Creating listener sockets from netlink requires correct bind/listen state and cleanup on failure. Fullmesh and laminar selection can create many subflows but is capped by `MPTCP_PM_ADDR_MAX` and configured limits. RCU deletion requires grace periods before freeing endpoint entries that active sockets may still read.

## Test/Build Signals

Runtime signals include successful `ip mptcp endpoint add/delete/flush/show`, limit set/get round-trips, duplicate and invalid flag rejection, listener creation for port endpoints, live connection reaction to new/removed endpoints, fullmesh and laminar subflow creation respecting limits, MP_PRIO updates on backup flag changes, and clean namespace teardown with no leaked endpoint/listener resources.
