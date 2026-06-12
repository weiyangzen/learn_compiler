# Research: sources/linux/net/mptcp/sockopt.c

## Purpose

`sockopt.c` implements MPTCP-specific `setsockopt()` and `getsockopt()` handling. It decides which SOL_SOCKET, SOL_IP, SOL_IPV6, SOL_TCP, and SOL_MPTCP options are supported, maps options onto the MPTCP parent socket or TCP subflows, synchronizes options to newly joined subflows, and fills MPTCP diagnostic structures.

## Important APIs and Data Structures

- `mptcp_setsockopt()` and `mptcp_getsockopt()` are exported through `mptcp_prot` in `protocol.c`.
- `sockopt_seq_inc()` and per-subflow `setsockopt_seq` detect whether a new subflow has inherited current MPTCP socket options.
- `mptcp_supported_sockopt()` is the allowlist for non-SOL_SOCKET option handling.
- SOL_SOCKET helpers synchronize keepalive, debug, priority, send/receive buffers, mark, incoming CPU, timestamping, linger, reuse/bind-device options, and MPTCP-only receive-low-water behavior.
- SOL_TCP helpers handle congestion control, cork, nodelay, keepalive tuning, maxseg, notsent low-water, TCP_INQ, fastopen first-subflow options, and no-op or unsupported cases.
- Diagnostic helpers include `mptcp_diag_fill_info()`, MPTCP_INFO, MPTCP_TCPINFO, MPTCP_SUBFLOW_ADDRS, and MPTCP_FULL_INFO support.
- `mptcp_sockopt_sync_locked()` applies stored parent socket options to a new subflow.
- `mptcp_set_rcvlowat()` implements MPTCP-specific receive-low-water behavior and receive-buffer propagation.

## Control Flow

`mptcp_setsockopt()` sends SOL_SOCKET options to `mptcp_setsockopt_sol_socket()` first. For other levels, unsupported options return `-ENOPROTOOPT`. If the connection has fallen back, the operation passes through to the first TCP subflow. Otherwise the request is dispatched by level.

Parent-only options are set directly on the MPTCP socket. First-subflow-only options force creation of the initial subflow while the MPTCP socket is unconnected/listening and call TCP sockopt handlers there. All-subflow options iterate over `msk->conn_list`, lock each subflow, apply the TCP/socket option, and increment the sockopt sequence on success. Options such as cork and nodelay can also trigger pending MPTCP data pushes.

`mptcp_sockopt_sync_locked()` is called when a subflow joins. It clears receive-low-water on the subflow, disables subflow-level notsent-lowat effects by setting TCP notsent low-water to `UINT_MAX`, then calls `sync_socket_options()` if the subflow sequence is stale.

`mptcp_getsockopt()` mirrors set behavior: fallback passes through to TCP; otherwise it returns MPTCP parent state for parent-owned options, first-subflow data for options such as TCP_INFO and TCP_MAXSEG, and SOL_MPTCP diagnostic payloads for MPTCP_INFO and subflow arrays.

## Dependencies

This file depends on `protocol.h` for MPTCP socket/subflow structures, PM diagnostic helpers, fallback checks, pending-push helpers, and receive readiness helpers. It uses kernel socket, TCP, IPv4, IPv6, userspace-copy, and diagnostic structures from networking headers.

It integrates with `protocol.c` through `mptcp_check_and_set_pending()`, `mptcp_write_space()`, `__mptcp_nmpc_sk()`, and `mptcp_epollin_ready()`, and with PM code for limits included in `mptcp_diag_fill_info()`.

## Integration Points

- Socket API: all user-level getsockopt/setsockopt calls for MPTCP sockets pass through this file via protocol callbacks.
- Subflow lifecycle: newly joined subflows call `mptcp_sockopt_sync_locked()` to inherit current parent state.
- Diagnostics: MPTCP_INFO and full/subflow info options expose MPTCP counters, PM limits, TCP_INFO per subflow, and local/remote subflow addresses.
- Send path: TCP_CORK, TCP_NODELAY, and TCP_NOTSENT_LOWAT influence MPTCP pending sends and write-space wakeups.
- Receive path: TCP_INQ and receive-low-water affect recvmsg control messages and poll/read readiness.

## Risks

- Sockopt semantics are intentionally not identical to TCP when multiple subflows exist. Unsupported options are rejected to avoid ambiguous or unsafe propagation.
- Synchronization depends on `setsockopt_seq` and socket state high bits. Incorrect sequence updates can leave new subflows with stale options.
- Options are applied under nested MPTCP and subflow locks; new option handling must respect existing lock ordering.
- Diagnostic array getters rely on user-provided struct sizes and pointers. Bounds checks and copy lengths must remain conservative for ABI compatibility.
- Some options update parent state then propagate to subflows; partial subflow failures can leave mixed state, with the first error returned.

## Test and Build Signals

- Build signals include successful references to TCP option helpers, MPTCP diagnostic UAPI structs, PM limit helpers, and IPv6 conditionals.
- Runtime tests should cover setting and getting supported SOL_SOCKET, SOL_IP, SOL_IPV6, SOL_TCP, and SOL_MPTCP options before connect, after connect, after MP_JOIN, and in TCP fallback.
- Diagnostics tests should validate MPTCP_INFO, MPTCP_TCPINFO, MPTCP_SUBFLOW_ADDRS, and MPTCP_FULL_INFO with short, exact, and oversized user buffers.
- Behavioral tests should verify cork/nodelay flushing, receive-low-water poll behavior, TCP_INQ cmsg output, congestion-control propagation, and new-subflow option inheritance.
