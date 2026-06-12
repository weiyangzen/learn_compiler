# Research: sources/linux/tools/testing/selftests/net/arp_ndisc_untracked_subnets.sh

## Purpose
This script verifies how routers learn untracked IPv4 gratuitous ARP and IPv6 unsolicited neighbor advertisements. It tests `arp_accept` and `accept_untracked_na` values 0, 1, and 2, including same-subnet versus off-subnet cases.

## Important APIs/Data Structures
Important variables define host/router interface names and IPv4/IPv6 addresses. The script uses `setup_ns`, `cleanup_ns`, `slowwait_for_counter`, and `tc_rule_handle_stats_get` from `lib.sh`, plus `ip`, `tc flower`, `arping`, and `ip neigh`.

## Control Flow
For ARP, setup creates router/host namespaces, veths, addresses, routes, and sets `arp_accept`; a host sends gratuitous ARP with `arping`, and `verify_arp()` checks whether the router created a neighbor entry. For IPv6, setup creates namespaces, installs a tc flower rule to observe unsolicited NA, sets ndisc sysctls, and `verify_ndisc()` checks for stale neighbor entries. Main option parsing can restrict tests to ARP or ndisc.

## Dependencies
It requires root, `ip`, `tcpdump` availability check, `arping`, tc flower support, IPv6, and namespace support.

## Integration Points
The top-level net Makefile lists this shell test. It integrates with common net selftest helpers and kernel neighbor discovery sysctl behavior.

## Risks
The script mutates global address variables inside combination tests, so test order matters. Missing tc or arping support causes skip or failure.

## Test/Build Signals
Each combination prints `[ OK ]` or `[FAIL]`. The script exits through the shell status of the final commands unless checks fail within the test framework.
