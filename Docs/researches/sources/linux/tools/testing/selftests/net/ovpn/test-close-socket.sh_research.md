# Research: sources/linux/tools/testing/selftests/net/ovpn/test-close-socket.sh

## Purpose
This OpenVPN selftest builds the normal multi-peer topology, sends ping traffic, then runs an iperf flow while relying on cleanup to close sockets and remove the module. TCP mode is selected by the separate wrapper.

## Important APIs/Data Structures
Local functions are `ovpn_test_exit`, `ovpn_prepare_network`, `ovpn_run_ping_traffic`, and `ovpn_run_iperf`. It reuses `common.sh` helpers for namespaces, peer registration, KTAP stages, background processes, and cleanup.

## Control Flow
The script sets `set -eE`, installs EXIT and ERR traps, prints a three-test KTAP plan, cleans old state, loads `ovpn`, then runs setup, ping traffic, and iperf throughput stages before calling `ktap_finished`.

## Dependencies
It depends on `common.sh`, `ip`, `modprobe`, `ping`, `iperf3`, `ovpn-cli`, the `ovpn` kernel module, peer files, and key material.

## Integration Points
It is both a standalone kselftest program and the sourced target of `test-close-socket-tcp.sh`, which changes the protocol to TCP.

## Risks
The test depends on background `ovpn-cli` socket owners and an iperf server exiting cleanly. Failures before `ovpn_test_finished=1` rely on the EXIT trap to print totals and remove namespaces.

## Test/Build Signals
Expected output is a three-stage KTAP run with passes for topology setup, ping traffic, and iperf throughput.
