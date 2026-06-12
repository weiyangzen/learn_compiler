# Research: sources/linux/tools/testing/selftests/net/netfilter/nft_nat.sh

## Purpose
This large shell selftest exercises nftables NAT behavior across three namespaces. It covers local DNAT, port-only DNAT, masquerade, redirect, port-shadowing mitigations, stateless address rewriting, and DNAT clash handling for IPv4, IPv6, and where supported `inet` NAT.

## Important APIs/Data Structures
The topology is `ns1 <-> ns0 <-> ns2`, with `ns0` acting as router/NAT device over `veth0` and `veth1`. Helper functions include `do_config()`, `check_counters()`, `check_ns0_counters()`, `reset_counters()`, `listener_ready()`, `file_cmp()`, and per-feature tests such as `test_local_dnat()`, `test_masquerade()`, `test_redirect()`, `test_port_shadowing()`, `test_stateless_nat_ip()`, and `test_dnat_clash()`. Nftables maps route source/destination addresses to named counters for validation.

## Control Flow
The script creates namespaces, veth pairs, IPv4/IPv6 addresses, routes, and namespace-local `inet filter` counters. It first proves baseline reachability and counter behavior, then repeatedly installs temporary NAT tables and validates packet paths using `ping` or `socat`. For port shadowing it creates UDP services on router and client namespaces, then tests default conntrack behavior and three mitigations: filter drop, `notrack`, and port address translation. Stateless NAT uses nft map assignments in prerouting and validates fragmented UDP payload transfer by comparing files.

## Dependencies
It sources `lib.sh` for kselftest helpers and requires `nft`, `socat`, `ip`, `ping`, `conntrack` for some subtests, `dd`, `cmp`, `grep`, and namespace/veth support. Kernel support must include nftables NAT, conntrack, IPv6 forwarding, masquerade, redirect, and stateless packet header modification.

## Integration Points
The script is part of the netfilter selftest suite and expects companion helper binaries/tools in the selftest directory. It reports skips for unavailable tools or unsupported `inet` NAT while continuing other applicable checks.

## Risks
The test is timing-sensitive around `socat` listeners and uses exact packet/byte counter expectations. Optional dependencies can convert individual sections into skips. Conntrack state must be flushed between port-shadowing rounds to avoid stale behavior.

## Test/Build Signals
Pass signals are printed per feature, ending with exit status `0`. A nonzero `ret` prints `FAIL:` plus the local `nft --version`. No compilation is needed for this script, but it depends on selftest helpers being available in the execution directory.
