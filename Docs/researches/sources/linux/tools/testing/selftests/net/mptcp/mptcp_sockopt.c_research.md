# Research: sources/linux/tools/testing/selftests/net/mptcp/mptcp_sockopt.c

## Purpose

`mptcp_sockopt.c` is a C helper that validates `SOL_MPTCP` socket options and selected inherited IP/TCP socket-option behavior on a simple MPTCP loopback connection. It checks `MPTCP_INFO`, `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`, packet counters, subflow address reporting, struct-size compatibility, and `IP_TOS` get/set semantics.

## Important APIs and Data Structures

- Local UAPI fallbacks: when headers lack definitions, the file defines `struct mptcp_info`, `struct mptcp_subflow_data`, `struct mptcp_subflow_addrs`, `struct mptcp_subflow_info`, `struct mptcp_full_info`, and option numbers `MPTCP_INFO`, `MPTCP_TCPINFO`, `MPTCP_SUBFLOW_ADDRS`, `MPTCP_FULL_INFO`.
- `struct so_state`: stores current and previous MPTCP samples, a `tcp_info`, one subflow address pair, receive deltas, and a flag indicating packet-stat availability.
- Socket helpers mirror `mptcp_inq.c`: address resolution, listener creation, connector creation, option parsing, fork, and child-status handling.
- Validation functions include `do_getsockopt_mptcp_info()`, `do_getsockopt_tcp_info()`, `do_getsockopt_subflow_addrs()`, `do_getsockopt_mptcp_full_info()`, and `do_getsockopt_bogus_sf_data()`.

## Control Flow

`main()` selects IPv4 or IPv6, initializes RNG, creates a pipe, forks a server, waits for server readiness, then forks a client. The server listens on loopback port `15432`, accepts one MPTCP connection, and echoes a received buffer after sampling socket options. The client connects, validates `IP_TOS`, samples socket options before data, sends a random buffer, reads the echo, validates data integrity, samples socket options after transfer, and closes.

The getsockopt checks deliberately validate both normal and malformed ABI inputs. `do_getsockopt_bogus_sf_data()` verifies rejection of invalid `mptcp_subflow_data` fields, correct output lengths, and forward compatibility when userspace provides larger structures or truncated payload sizes. `MPTCP_FULL_INFO` is optional; `EOPNOTSUPP` skips that part while preserving the rest of the test.

## Dependencies

- Linux MPTCP socket option support under `SOL_MPTCP`.
- Linux TCP info fields such as `tcpi_bytes_sent` and `tcpi_bytes_received`.
- Loopback networking in the current namespace.
- `mptcp_sockopt.sh` runs this helper in a sandbox namespace for IPv4 and IPv6.

## Integration Points

This helper complements `mptcp_sockopt.sh`, which prepares namespaces and runs `./mptcp_sockopt` and `./mptcp_sockopt -6` after checking `mptcp_diag_fill_info`. It shares local socket/fork patterns with `mptcp_inq.c` and emits only process exit status, leaving TAP formatting to the shell wrapper.

## Risks

- The test uses `assert()` heavily; compiling with assertions disabled would hide failures.
- Counter checks can require small sleeps and retries because TCP/MPTCP byte accounting may lag active transfers.
- Local UAPI fallback structs must remain compatible with kernel definitions; stale fallback definitions could produce false failures against newer kernels.
- Fixed port `15432` can conflict if the namespace is not isolated.
- `MPTCP_FULL_INFO` behavior is feature-dependent and therefore partially optional.

## Test and Build Signals

Exit `0` means all mandatory option checks passed. `EOPNOTSUPP` for `MPTCP_FULL_INFO` prints a skip message for that section only. Failures exit through `assert()`, `die_perror()`, or `xerror()`. The shell harness reports these as `sockopt v4` and `sockopt v6` TAP subtests.
