# Research: sources/linux/tools/testing/selftests/net/mptcp/userspace_pm.sh

## Purpose

`userspace_pm.sh` validates userspace MPTCP path-manager behavior through live PM netlink events and token-scoped commands. It creates persistent IPv4 and IPv6 MPTCP connections, sends ADD_ADDR and RM_ADDR commands, creates and destroys subflows, verifies mixed IPv4/IPv6 subflows, checks MP_PRIO counters, and validates listener-created/listener-closed events.

## Important APIs and Data Structures

- Event constants are imported from `mptcp_lib.sh`: `ANNOUNCED`, `REMOVED`, `SUB_ESTABLISHED`, `SUB_CLOSED`, `LISTENER_CREATED`, and `LISTENER_CLOSED`.
- Persistent state tracks event files and PIDs, client/server connection PIDs, tokens, client source ports, app ports, new advertised ports, and random address IDs.
- `make_connection()` starts long-lived `mptcp_connect` client/server pairs for IPv4 or IPv6, captures tokens and side flags from PM events, and stores per-family process/token state.
- Verification helpers parse event files with `mptcp_lib_evts_get_info()` and compare expected fields with `mptcp_lib_check_expected()`.
- PM operations use `./pm_nl_ctl ann`, `rem`, `csf`, `dsf`, `set`, and `listen` inside the relevant namespace.

## Control Flow

The script checks MPTCP, kallsyms, userspace PM support via `/proc/sys/net/mptcp/pm_type`, and `ip`. It creates two namespaces, validates optional `path_manager` to `pm_type` sysctl mapping, sets `pm_type=1` in both namespaces, configures one veth pair with two IPv4 and two IPv6 address pairs, creates a small transfer file, and starts PM event capture in both namespaces.

It then establishes one IPv4 and one IPv6 MPTCP connection from `ns2` to `ns1`, capturing client/server tokens and client source ports. `test_announce()` verifies invalid-token no-op behavior and ADD_ADDR event fields for client-to-server and server-to-client, with reused and new ports. `test_remove()` validates RM_ADDR invalid-token/invalid-ID no-op behavior and successful remove events. `test_subflows()` creates listeners, announces addresses, creates and destroys IPv4/IPv6 subflows in both directions, and checks subflow event fields. `test_subflows_v4_v6_mix()` creates an IPv4 subflow on an IPv6 connection. `test_prio()` sends an MP_PRIO backup flag update and checks MIB counters. `test_listener()` validates listener events when supported.

## Dependencies

- Sources `mptcp_lib.sh`.
- Requires `mptcp_connect`, `pm_nl_ctl`, MPTCP userspace PM sysctl support, `ip`, and PM event support.
- Relies on kernel MPTCP event formatting from `pm_nl_ctl events` and MIB counters `MPTcpExtMPPrioTx` and `MPTcpExtMPPrioRx`.
- Uses fixed application and advertised ports in the `50002` to `50004` range.

## Integration Points

This script is the dedicated userspace PM event/control selftest. It exercises `pm_nl_ctl.c` commands that are not covered by simple endpoint list tests: token-scoped announce/remove and subflow create/destroy. It also overlaps with `mptcp_join.sh` userspace PM coverage but keeps long-lived connections and explicit event assertions in one focused file.

## Risks

- Event parsing is asynchronous and uses sleeps/polling; slow event delivery can cause false failures.
- Random address IDs can theoretically collide with unexpected existing state, though namespaces are freshly created.
- Persistent background `mptcp_connect`, `pm_nl_ctl events`, and listener processes require cleanup; missed cleanup can leave namespace processes running until namespace teardown.
- The script has one apparent wait call using `${port}` in `make_connection()` even though the active variable is `app_port`; behavior depends on the sourced wait helper and shell expansion.
- Fixed ports can conflict if namespace isolation fails.

## Test and Build Signals

The script exits `KSFT_SKIP` when userspace PM support is unavailable. Otherwise it records TAP entries for initialization, connection establishment, announce/remove/subflow/prio/listener checks, and exits `KSFT_FAIL` on any failed assertion. Diagnostics are printed through the shared library result helpers.
