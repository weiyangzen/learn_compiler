# Research: sources/linux/tools/testing/selftests/net/openvswitch/openvswitch.sh

## Purpose
This shell harness runs kernel Open vSwitch datapath selftests. It creates short-lived sandboxes, datapaths, veth-backed network namespaces, tunnel ports, flows, and packet generators to validate ARP/IP forwarding, conntrack, NAT, netlink validation, upcalls, tunnel metadata, tunnel lifetime, drop reasons, and psample output.

## Important APIs/Data Structures
The main API surface is shell functions: `sbx_add`, `ovs_sbx`, `ovs_add_dp`, `ovs_add_if`, `ovs_add_flow`, `ovs_add_netns_and_veths`, `ovs_wait`, `run_test`, and the `test_*` functions named by the `tests` table. State is stored in `ovs_base`, `ovs_dir`, cleanup scripts, `WAIT_TIMEOUT`, `TRACING`, and `ksft_skip`.

## Control Flow
Option parsing sets tracing, verbosity, and pause behavior. The `tests` table is walked as name/description pairs, each dispatched through `run_test`, which checks Python dependency hints and the `openvswitch` module before evaluating `test_${name}`. Individual tests build topology, install flows with `ovs-dpctl.py`, run traffic, verify logs or counters, then cleanup runs through the generated `cleanup` file and the EXIT trap.

## Dependencies
It depends on Bash, `ip`, network namespaces, `python3`, the sibling `ovs-dpctl.py`, Open vSwitch generic netlink support, and optional tools such as `arping`, `nc`, `tcpdump`, `perf`, and `pahole` for specific tests.

## Integration Points
The script is a kselftest program and reports kselftest-style `[ OK ]`, `[FAIL]`, `[SKIP]`, `[NOMOD]`, and `[PYLIB]` statuses. It integrates tightly with `ovs-dpctl.py` for datapath/vport/flow control and with kernel tracing or psample netlink events for observability checks.

## Risks
The tests are timing and environment sensitive: namespace cleanup, background upcall readers, `dmesg` matching, psample/perf availability, and OVS feature-version negotiation can all cause false failures. A stale cleanup file or killed background process can also leave datapaths or netns objects behind.

## Test/Build Signals
Positive signals are per-test `[ OK ]` lines, `debug.log` entries showing successful command execution, expected grep matches in upcall/psample logs, and zero packet counts on intended drop rules. Skip signals are missing module, Python pyroute2 support, or optional tools required by a narrower test.
