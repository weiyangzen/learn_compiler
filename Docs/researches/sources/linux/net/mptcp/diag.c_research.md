# Research: sources/linux/net/mptcp/diag.c

## Purpose

`diag.c` attaches MPTCP subflow-specific diagnostic data to TCP ULP inet_diag output. It reports MPTCP tokens, endpoint IDs, subflow flags, and privileged sequence mapping details.

## Important APIs/Data Structures

- `subflow_get_info()` fills the nested `INET_ULP_INFO_MPTCP` netlink attribute.
- `subflow_get_info_size()` computes the attribute space needed for normal and CAP_NET_ADMIN callers.
- `mptcp_diag_subflow_init()` installs the callbacks into `struct tcp_ulp_ops`.
- Reported attributes include `MPTCP_SUBFLOW_ATTR_TOKEN_REM`, `TOKEN_LOC`, `FLAGS`, local/remote IDs, and privileged mapping counters.

## Control Flow

Listeners return no extra subflow info. Established/non-listening sockets start a nested netlink attribute, take the socket lock with `lock_sock_fast()`, read ULP data under RCU, compose flags from the subflow context, and emit mandatory token/id fields. For callers with net admin capability, it also emits relative write sequence, map DSN, subflow sequence, SSN offset, and mapped data length. On any size failure it cancels the nest and releases locks.

## Dependencies

The file depends on inet_diag netlink attributes, TCP ULP storage, MPTCP subflow context fields from `protocol.h`, socket locking, RCU, and netlink capability decisions made by callers.

## Integration Points

`mptcp_diag_subflow_init()` is called when MPTCP initializes its TCP ULP operations. `mptcp_diag.c` provides MPTCP-level socket diagnostics, while this file augments TCP subflow diagnostics exposed through inet_diag.

## Risks

The ULP data pointer can be absent during teardown, so the code must gracefully emit no data. Privileged sequence fields are deliberately gated by CAP_NET_ADMIN. Attribute size calculation must match `subflow_get_info()` or dumps can fail with `-EMSGSIZE`. Locking order uses socket lock plus RCU and must avoid racing ULP teardown.

## Test/Build Signals

Build with MPTCP and inet_diag consumers. Runtime signals include `ss -ti` or inet_diag dumps showing MPTCP subflow flags/tokens, extra sequence fields only for privileged callers, no data for listener sockets, and stable output while subflows are connecting or closing.
