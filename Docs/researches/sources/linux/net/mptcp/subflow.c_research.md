# Research: sources/linux/net/mptcp/subflow.c

## Purpose

This file implements the MPTCP TCP-ULP subflow layer. It adapts ordinary TCP sockets and request sockets into MPTCP subflows, handles MP_CAPABLE and MP_JOIN handshakes, validates data sequence mappings, coordinates fallback/reset behavior, and installs IPv4/IPv6 protocol operation overrides used by MPTCP.

## Important APIs and Data Structures

Key exported or externally visible APIs include `mptcp_subflow_init_cookie_req()`, `mptcp_subflow_reqsk_alloc()`, `mptcp_subflow_reset()`, `__mptcp_sync_state()`, `mptcp_subflow_drop_ctx()`, `__mptcp_subflow_fully_established()`, `mptcp_subflow_data_available()`, `mptcp_space()`, `mptcp_info2sockaddr()`, `__mptcp_subflow_connect()`, `mptcp_subflow_create_socket()`, `mptcp_subflow_queue_clean()`, `mptcp_subflow_init()`, and `mptcp_subflow_v6_init()`.

The central data structures are `struct mptcp_subflow_context`, `struct mptcp_subflow_request_sock`, `struct mptcp_sock`, TCP request socket ops, TCP ULP ops, and protocol override structs. Local state is driven by flags such as `mp_capable`, `mp_join`, `request_mptcp`, `request_join`, `fully_established`, `map_valid`, `data_avail`, and reset/fallback fields.

## Control Flow

Inbound SYN processing starts through overridden route/request callbacks. `subflow_init_req()` initializes MPTCP request state, then `subflow_check_req()` parses MPTCP options, creates MP_CAPABLE tokens, resolves MP_JOIN tokens, enforces endpoint/port policy, and prepares HMAC/nonces. Syncookie ACK reconstruction goes through `mptcp_subflow_init_cookie_req()`.

Accepted children are finalized in `subflow_syn_recv_sock()`. MP_CAPABLE children clone or initialize the owning MPTCP socket; MP_JOIN children validate the third-ACK HMAC and attach to the existing MPTCP socket. Active connects use `mptcp_subflow_create_socket()` plus `__mptcp_subflow_connect()`, then `subflow_finish_connect()` validates SYN/ACK options and either completes MP_CAPABLE/MP_JOIN or falls back/resets.

Receive-side data flow is centered on `mptcp_subflow_data_available()`, `get_mapping_status()`, and `subflow_check_data_avail()`. DSS mappings are parsed from skb extensions, checked against TCP sequence space, optionally data-checksummed, then exposed to the MPTCP parent. Bad mappings trigger fallback, MP_FAIL, or active reset depending on state.

## Dependencies

The file depends on Linux TCP internals, TCP ULP registration, request-socket operations, IPv4/IPv6 address-family operations, MPTCP option parsing and crypto helpers from `protocol.h`, MPTCP path-manager helpers, MPTCP MIB counters, tracepoints, memory cgroup helpers, socket cgroup data, and optional `CONFIG_MPTCP_IPV6` and `CONFIG_BPF_SYSCALL` paths.

## Integration Points

It integrates with TCP by replacing request-sock ops, `inet_connection_sock_af_ops`, socket callbacks, and selected `proto` hooks. It integrates with MPTCP core by creating subflow contexts, linking subflows into `msk->conn_list`, scheduling MPTCP work, propagating parent state, and notifying path-manager events. It also touches diag behavior through `mptcp_diag_subflow_init()` and uses token/syncookie helpers from the neighboring MPTCP files.

## Risks

This file is concurrency-sensitive: parent and subflow socket locks, request queue locks, RCU context lifetime, delegated callbacks, and timer/work scheduling all interact. Incorrect fallback or reset paths can leak references, leave a child with stale ULP state, or break accept queue invariants. DSS mapping logic is protocol-critical; off-by-one handling around DATA_FIN, partial skb consumption, checksums, and 32-bit DSN expansion can corrupt stream ordering. IPv6 mapped-address operation swaps and protocol override undo paths also need careful symmetry.

## Test and Build Signals

Build coverage requires MPTCP plus TCP ULP support, with separate coverage for `CONFIG_MPTCP_IPV6`, syncookies, fastopen, cgroup/memcg, and BPF sockmap-related builds. Runtime signals include MPTCP selftests for MP_CAPABLE, MP_JOIN, backup subflows, join-port policy, checksum enabled/disabled, syncookie handshakes, fallback through middlebox-like DSS loss, DATA_FIN handling, and subflow close/reset behavior. MIB counters and tracepoints provide useful diagnostics for handshake and mapping failures.
