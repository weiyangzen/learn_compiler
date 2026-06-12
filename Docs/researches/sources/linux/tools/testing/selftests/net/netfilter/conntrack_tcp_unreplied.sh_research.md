# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_tcp_unreplied.sh

## Purpose
`conntrack_tcp_unreplied.sh` checks that unreplied TCP conntrack entries eventually time out and do not prevent a later NAT redirect from taking effect.

## Important APIs/Data Structures
It creates namespaces `ns1` and `ns2`, routes a virtual destination `10.99.99.99` through `ns2`, uses `socat` as client/server, nft counters `connreq` and `redir`, and sets `net.netfilter.nf_conntrack_tcp_timeout_syn_sent=10`.

## Control Flow
The script first enables conntrack in `ns1`, starts a TCP listener in `ns2`, installs input counter rules in `ns2`, and launches repeated connection attempts from `ns1` to `10.99.99.99:80`. After confirming an unreplied conntrack entry exists, it adds an nft NAT redirect to port `8080`, waits for a redirected conntrack entry, and validates the redirect counter.

## Dependencies
It requires `nft`, `conntrack`, `socat`, `ip`, root namespace support, and TCP conntrack/NAT.

## Integration Points
This test integrates delayed NAT rule insertion with conntrack expiration behavior in the namespace receiving the routed virtual-IP traffic.

## Risks
Timeout and busywait behavior can be slow or flaky if connection attempts do not line up with conntrack expiration. Cleanup kills processes in both namespaces.

## Test/Build Signals
Success prints `PASS: redirection counter has expected values`. Missing redirect or counter mismatch sets `ret=1` and prints diagnostics.
