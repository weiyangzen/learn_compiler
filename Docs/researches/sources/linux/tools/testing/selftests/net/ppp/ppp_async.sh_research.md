# Research: sources/linux/tools/testing/selftests/net/ppp/ppp_async.sh

## Purpose

`ppp_async.sh` validates asynchronous PPP over a virtual serial link. It creates a pair of PTYs with `socat`, starts `pppd` in separate server/client namespaces, and verifies IP connectivity and TCP throughput over `ppp0`.

## Important APIs/Data Structures

- `TTY_DIR`, `TTY_SERVER`, and `TTY_CLIENT` identify temporary PTY symlinks.
- `cleanup()` removes namespaces, kills `socat`, and deletes the temporary directory.
- `ppp_common_init()` and `ppp_test_connectivity()` come from `ppp_common.sh`.
- The script loads the `ppp_async` kernel module with `modprobe -q`.

## Control Flow

The script sources `ppp_common.sh`, creates a temporary PTY directory, installs an exit trap, initializes requirements and namespaces, loads `ppp_async`, then runs `socat` to create linked PTYs. After `slowwait` observes the server symlink, it starts `pppd` as a server in `NS_SERVER` with explicit local/peer addresses, starts the client `pppd` in `NS_CLIENT` with `updetach`, runs shared connectivity checks, logs the result, and exits with `EXIT_STATUS`.

## Dependencies

It depends on root privileges, `socat`, `pppd`, `iperf3`, the `ppp_async` kernel module, `ip netns`, and helpers from `../lib.sh` via `ppp_common.sh`.

## Integration Points

The test integrates with PPP line discipline and network-device creation in the kernel. `pppd` configures `ppp0` inside each namespace, and `ppp_test_connectivity()` checks the expected client address, ICMP reachability to the server, and an `iperf3` transfer.

## Risks

PTY symlink creation is asynchronous, so the `slowwait` timeout is a timing dependency. If `pppd` behavior or logging changes, failures may only surface as missing `ppp0` address or connectivity failure. Cleanup must kill the background `socat` process to avoid leaked PTYs.

## Test/Build Signals

The success signal is `log_test "PPP async"` with a zero `EXIT_STATUS`. Skip signals come from missing commands or non-root execution in shared initialization. Connectivity failures are recorded by `check_err` around `ping` and `iperf3`.
