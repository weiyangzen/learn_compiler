# Research: sources/linux/tools/testing/selftests/bpf/test_xsk.sh

## Purpose
`test_xsk.sh` is the AF_XDP selftest harness. It validates prerequisites, creates a randomized veth pair unless a physical interface is supplied, and runs the `xskxceiver` test suite in normal softirq and busy-poll configurations.

## Important APIs/data structures
The script sources `xsk_prereqs.sh`, uses `XSKOBJ` and helper functions from it, and parses options `-v`, `-i IFACE`, `-d`, `-m MODE`, `-l`, `-t TEST_NAME`, and `-h`. It creates randomized `VETH0` and `VETH1` names from `/dev/urandom`, tracks `MTU`, optional `ETH`, `MODE`, `TEST`, `debug`, `list`, `help`, `busy_poll`, `statusList`, and `TEST_NAME`. Key local functions are `ctrl_c()` and `setup_vethPairs()`.

## Control flow
After option parsing and prerequisite checks, list/help paths invoke `xskxceiver` directly. If no physical interface is supplied, it validates root execution, veth support, and `ip`, then creates the veth pair. In debug mode it prints the interface arguments and exits with interfaces left up. Otherwise it builds `ARGS`, records prerequisite status, runs `exec_xskxceiver` for the softirq test, cleans up or restores the interface, enables busy-poll sysctls/knobs, sets up again if needed, runs `exec_xskxceiver`, cleans up, then summarizes recorded statuses.

## Dependencies
It depends on Bash, `xsk_prereqs.sh`, `ip`, `/dev/urandom`, AF_XDP kernel support, veth or a supplied interface, `xskxceiver`, and administrative privileges for interface and sysfs changes.

## Integration points
The script is the kselftest entry point for `xskxceiver.c` scenarios. It delegates most validation, status reporting, cleanup, and execution to sourced helpers, while owning topology setup and option forwarding.

## Risks
Random veth names can still collide, though unlikely. Busy-poll setup writes sysfs knobs and assumes those files exist. Sourced helper behavior is essential but not visible in this file. In debug mode interfaces are intentionally left up, which can affect later tests. Cleanup differs for generated veth pairs versus physical interfaces.

## Test/build signals
Success prints `All tests successful!` after the summary and exits 0. Failures are captured in `statusList` and cause exit 1. Prerequisite failures use kselftest status codes from `xsk_prereqs.sh`.
