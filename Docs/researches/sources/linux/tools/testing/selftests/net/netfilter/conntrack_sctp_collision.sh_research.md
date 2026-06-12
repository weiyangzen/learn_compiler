# Research: sources/linux/tools/testing/selftests/net/netfilter/conntrack_sctp_collision.sh

## Purpose
`conntrack_sctp_collision.sh` tests an SCTP simultaneous-init collision scenario through conntrack, modeled after a packet sequence where both peers send `INIT` and delayed `INIT ACK` traffic must remain valid.

## Important APIs/Data Structures
The topology is `SERVER_NS <-> ROUTER_NS <-> CLIENT_NS`. It uses fixed server/client IPv4 addresses and ports, `tc htb` plus `netem delay 1200ms` to delay server-side SCTP `INIT_ACK`, router iptables state rules dropping invalid/untracked forwarding, and the generated `sctp_collision` helper.

## Control Flow
`setup()` creates namespaces, veth links, routes, forwarding, qdisc/class/filter delay, iptables state filters, loads SCTP, and lowers client `association_max_retrans`. `do_test()` runs the helper in server mode and then client mode. Cleanup kills helper processes and deletes namespaces.

## Dependencies
It requires `ip`, `tc` with netem, `iptables`, SCTP kernel/module support, root privileges, and the `sctp_collision` executable.

## Integration Points
The generated helper supplies SCTP endpoint behavior; this script supplies timing and netfilter state filtering to reproduce the conntrack collision case.

## Risks
The test is sensitive to SCTP support and qdisc availability. The exact delay is chosen to reproduce a race and may be timing-dependent on slow systems.

## Test/Build Signals
The script prints `Test for SCTP Collision in nf_conntrack:` and `PASS!` when the helper completes successfully. Failure or unsupported netem returns nonzero or kselftest skip.
