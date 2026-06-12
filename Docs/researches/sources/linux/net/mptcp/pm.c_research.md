# Research: sources/linux/net/mptcp/pm.c

## Purpose

`pm.c` is the MPTCP path-manager core state machine. It provides address comparison helpers, ADD_ADDR retransmission tracking, PM event scheduling, subflow acceptance/accounting, control-option signaling, stale-subflow detection, PM data initialization, and registration of path-manager implementations.

## Important APIs/Data Structures

- `struct mptcp_pm_add_entry` tracks an announced ADD_ADDR, retransmission count, timer, owning socket, and RCU lifetime.
- Address helpers include `mptcp_pm_addr_families_match()`, `mptcp_addresses_equal()`, `mptcp_local_address()`, and `mptcp_remote_address()`.
- Announcement helpers include `mptcp_pm_announce_addr()`, `mptcp_pm_alloc_anno_list()`, `mptcp_pm_del_add_timer()`, and `mptcp_pm_add_addr_signal()`.
- Removal/priority helpers include `mptcp_pm_remove_addr()`, `mptcp_pm_rm_addr_signal()`, `mptcp_pm_rm_subflow()`, and `mptcp_pm_mp_prio_send_ack()`.
- Event handlers include `mptcp_pm_new_connection()`, `mptcp_pm_fully_established()`, `mptcp_pm_add_addr_received()`, `mptcp_pm_rm_addr_received()`, and `mptcp_pm_worker()`.
- Registration APIs include `mptcp_pm_register()`, `mptcp_pm_unregister()`, `mptcp_pm_find()`, and `mptcp_pm_get_available()`.

## Control Flow

Connection events set PM status bits under `msk->pm.lock` and schedule MPTCP work. The worker consumes ADD_ADDR_SEND_ACK and RM_ADDR_RECEIVED locally, then delegates kernel PM status bits to `__mptcp_pm_kernel_worker()`. When an ADD_ADDR is queued for transmission, the PM stores local or echoed remote address state in `addr_signal`, schedules an ACK on a suitable active subflow, and may allocate a retransmission timer entry. Timer callbacks retry ADD_ADDR up to `ADD_ADDR_RETRANS_MAX`, using current subflow RTOs bounded by the per-net add-address timeout.

Incoming ADD_ADDR either triggers userspace PM echo/drop behavior, forced echo for disallowed ID0 or accept-disabled cases, or schedules kernel PM work to create subflows. Incoming RM_ADDR schedules work that closes matching subflows and updates counters. MP_PRIO changes update subflow backup state and emit events; MP_FAIL disables further subflow creation and sends an infinite-map response where needed.

Subflow admission enforces userspace or kernel PM limits, updates extra-subflow counters, and turns off acceptance when limits are reached. Stale detection counts retransmission periods with no receive timestamp progress; if alternatives exist, it marks the subflow stale, reinjects data, and pushes pending data. Initialization resets PM state based on the current configured PM type and kernel limits.

## Dependencies

The file depends on `protocol.h` MPTCP socket/subflow structures, `mib.h`, timer APIs, spinlocks, RCU lists, TCP socket state and ACK helpers, MPTCP event notification, userspace PM hooks, and kernel PM functions from `pm_kernel.c`.

## Integration Points

`options.c` calls this file for ADD_ADDR/RM_ADDR/MP_PRIO/MP_FAIL receipt and option emission. `ctrl.c` supplies PM type and timeout/limit settings. `pm_kernel.c` supplies kernel endpoint selection and worker logic. Userspace PM code implements alternate local-id and backup lookups. Protocol/subflow code calls connection and subflow event handlers.

## Risks

ADD_ADDR retransmission races with cancellation are managed by `retrans_times`, RCU, and timer shutdown; mistakes can cause use-after-free or duplicate announcements. PM status bits are shared across packet, timer, and worker contexts. Address equality must handle IPv4-mapped IPv6 consistently. Option-space exhaustion can clear ADD_ADDR signals and force state progression. Subflow counters must stay balanced on accept, close, remove, and userspace/kernel PM paths.

## Test/Build Signals

Runtime signals include ADD_ADDR retransmission and echo behavior, RM_ADDR closing the intended subflows, MP_PRIO backup toggles, MP_FAIL infinite fallback, path-manager events delivered to userspace, stale-subflow MIB counters, correct `available_path_managers`, and no timer/RCU warnings during socket teardown.
