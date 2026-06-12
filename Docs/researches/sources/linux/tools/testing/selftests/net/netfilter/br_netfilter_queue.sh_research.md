# Research: sources/linux/tools/testing/selftests/net/netfilter/br_netfilter_queue.sh

## Purpose
`br_netfilter_queue.sh` tests bridge netfilter forwarding with nfnetlink queue under concurrent conntrack flushing. It is aimed at catching taint or instability while broadcast packets are queued from a bridge path.

## Important APIs/Data Structures
It uses namespaces `c1`, `c2`, `c3`, and `sender`, a root namespace bridge `br0`, per-port veth devices, an nftables forward rule that queues ICMP packets to queue `0` with `bypass`, and the generated `./nf_queue` helper.

## Control Flow
The script re-executes itself under `unshare -n`, builds the bridge topology, verifies unicast pings, loads an nft queue rule, starts `nf_queue -t 5`, waits for queue registration through `/proc/self/net/netfilter/nfnetlink_queue`, concurrently flushes conntrack, sends flood broadcast pings, then checks kernel taint.

## Dependencies
It requires `nft`, `conntrack`, `ip`, `ping`, `br_netfilter`, the compiled `nf_queue` helper, and root namespace manipulation support.

## Integration Points
The script combines bridge forwarding, `br_netfilter`, conntrack state, nft queue verdicting, and the user-space queue consumer from `nf_queue.c`.

## Risks
The queue readiness check reads procfs from the current network namespace; setup must match the unshared namespace. The stress window is short but race-oriented, so intermittent behavior is possible.

## Test/Build Signals
Unicast ping failures exit with distinct codes. A clean run ends with `PASS: kernel not tainted`; taint dumps `dmesg` and exits `1`.
