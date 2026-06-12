# Research: sources/linux/tools/testing/selftests/net/rds/test.py

## Purpose

`test.py` is the RDS traffic workload for the RDS selftest. It creates two namespaces connected by veth, applies optional netem impairment, sends 50,000 hashed messages over RDS TCP transport, exercises RDS info getsockopts and sysctls, captures packets, and verifies data integrity.

## Important APIs/Data Structures

- Constants `NET0`, `NET1`, `VETH0`, and `VETH1` name namespaces and interfaces.
- `netns_socket()` forks, enters a namespace with `setns`, creates an RDS socket, and passes the fd back via `socket.send_fds`.
- `send_hashes` and `recv_hashes` track per-direction SHA-256 transcript hashes.
- `epoll` drives nonblocking receive readiness.
- `RDS_INFO_FIRST` and `RDS_INFO_LAST` enumerate RDS getsockopt info IDs.

## Control Flow

The script parses log directory, timeout, and netem percentages. It creates namespaces and a veth pair, assigns /32 addresses and routes, verifies connectivity with `ping`, starts `tcpdump` in both namespaces, applies `tc netem`, arms an optional alarm, creates RDS sockets inside the namespaces, and sends until 50,000 messages have been accepted. Receive loops drain data up to the sent count, while sysctls are adjusted each outer iteration. After transmission, the script probes RDS info getsockopts, stops tcpdump, moves pcaps into the log directory, compares per-flow send and receive hashes, and exits.

## Dependencies

It depends on Python 3.9 features for fd passing, `ctypes` access to `setns`, `ip` helper from `../lib.py.utils`, root namespace operations, RDS socket support, `ping`, `/usr/sbin/tcpdump`, `/usr/sbin/tc`, and RDS sysctls.

## Integration Points

`run.sh` invokes this script under `strace`, passes timeout/log/netem options, and preserves diagnostics. The test integrates with kernel RDS TCP transport by ensuring sockets are created in different network namespaces so RDS does not select loop transport.

## Risks

Namespace cleanup is not explicit in this file, so runner isolation matters. Hardcoded `/usr/sbin/tcpdump` and `/usr/sbin/tc` paths may not match all systems. The workload is large and can be sensitive to timeout, packet impairment, and buffer behavior. The getsockopt buffer is capped at 1024 due to Python limitations, so `ENOSPC` is tolerated.

## Test/Build Signals

Success requires matching per-flow SHA-256 transcripts and prints `Success`. Failures include missing received data, hash mismatch, command failures, or timeout. Pcaps for both namespaces and runner strace logs are diagnostic outputs.
