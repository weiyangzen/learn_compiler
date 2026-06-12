# Research: sources/linux/tools/testing/selftests/net/netfilter/packetdrill/common.sh

## Purpose
This shell fragment prepares TCP and conntrack-related sysctl state for packetdrill-based netfilter tests. It standardizes kernel networking defaults so packet timing and behavior are reproducible.

## Important APIs/Data Structures
The file is not a standalone test; it mutates kernel state with `modprobe`, `sysctl`, `ip tcp_metrics`, `tc qdisc`, and an `$xtables` rule. It configures conntrack invalid logging, TCP buffer ranges, congestion control, slow-start behavior, ECN, `tcp_notsent_lowat`, tun-device qdisc, and an INPUT conntrack match.

## Control Flow
Commands run top-to-bottom when sourced by a packetdrill harness. It loads `nf_conntrack`, enables logging of invalid conntrack protocol 6 packets, flushes TCP metrics, sets TCP memory and behavior sysctls, attempts to set a tun0 `pfifo` qdisc, and appends a conntrack-based xtables rule for new TCP SYNs.

## Dependencies
Dependencies include `modprobe`, `sysctl`, `ip`, `tc`, and an externally supplied `$xtables` command. It expects a `tun0` device and enough privilege to change sysctls, qdiscs, and firewall rules.

## Integration Points
This file is shared setup for `tools/testing/selftests/net/netfilter/packetdrill/*.pkt` tests. The `$xtables` variable is an integration point with whichever iptables frontend the caller selected.

## Risks
Because it changes global sysctls and qdisc state, it should run in controlled selftest environments. If `tun0` is absent or `$xtables` is unset, later packetdrill tests may fail for setup rather than kernel behavior.

## Test/Build Signals
The fragment itself prints no pass/fail result. Its signal is indirect: downstream packetdrill tests should observe stable TCP behavior and conntrack state after sourcing it.
