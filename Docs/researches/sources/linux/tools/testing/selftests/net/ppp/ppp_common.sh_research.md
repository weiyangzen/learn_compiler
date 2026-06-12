# Research: sources/linux/tools/testing/selftests/net/ppp/ppp_common.sh

## Purpose

`ppp_common.sh` provides shared setup and validation helpers for PPP selftests. It centralizes dependency checks, namespace creation, PPP address expectations, and connectivity/throughput validation.

## Important APIs/Data Structures

- `IP_SERVER=192.168.200.1` and `IP_CLIENT=192.168.200.2` define the PPP endpoint addresses.
- `ppp_common_init()` checks for required commands, validates root, and creates `NS_SERVER` and `NS_CLIENT`.
- `ppp_check_addr(dev, addr, ns)` checks for an IPv4 address on a device inside a namespace.
- `ppp_test_connectivity()` waits for client-side `ppp0`, runs `ping`, starts `iperf3` server, and runs an `iperf3` client.

## Control Flow

The file sources `../lib.sh` and exposes functions for test scripts. A concrete test calls `ppp_common_init()`, creates its PPP transport, starts server/client `pppd`, and then calls `ppp_test_connectivity()`. The connectivity helper waits up to ten seconds for the client address, sends three ICMP packets from client to server, starts a one-shot daemonized `iperf3` server in the server namespace, waits for TCP port 5201, and runs a short zero-copy client transfer.

## Dependencies

The helper depends on `lib.sh` functions and variables such as `require_command`, `setup_ns`, `slowwait`, `wait_local_port_listen`, `check_err`, `ksft_skip`, and `EXIT_STATUS`. Runtime tools are `socat`, `pppd`, `iperf3`, `ip`, and `ping`.

## Integration Points

It is sourced by `ppp_async.sh` and `pppoe.sh`. It hides the common kselftest namespace model so PPP transport-specific scripts only need to create the underlying link and start `pppd`.

## Risks

The helper assumes the PPP device is named `ppp0` on the client side and that the server/client address pair is accepted by both test variants. Fixed port 5201 can conflict inside the namespace only if prior cleanup failed. Missing root privileges cause a skip rather than partial setup.

## Test/Build Signals

Failures are propagated through `check_err` and `EXIT_STATUS`; skips use `ksft_skip`. A successful caller should have a configured `ppp0`, successful ICMP exchange, and successful `iperf3` transfer.
