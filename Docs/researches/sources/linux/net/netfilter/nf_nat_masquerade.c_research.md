# Research: sources/linux/net/netfilter/nf_nat_masquerade.c

## Purpose
`nf_nat_masquerade.c` implements dynamic-source-address NAT for IPv4 and IPv6 and registers notifier-driven cleanup when masqueraded devices or addresses disappear.

## Important APIs/data structures
- `nf_nat_masquerade_ipv4()` and `nf_nat_masquerade_ipv6()` create source NAT ranges using the selected outgoing interface address.
- `struct masq_dev_work` describes deferred conntrack cleanup for a net namespace, address, device ifindex, and iterator predicate.
- `nf_nat_masquerade_inet_register_notifiers()` and `_unregister_notifiers()` manage shared notifier registration with `masq_refcnt`.
- `masq_worker_count` bounds queued cleanup work.

## Control flow
IPv4 masquerade validates postrouting, obtains conntrack, skips source address zero, selects an output source address with `inet_select_addr()`, stores the output ifindex in the NAT extension, and calls `nf_nat_setup_info()` for source NAT. IPv6 uses `ipv6_dev_get_saddr()` and otherwise follows the same pattern.

Device-down and address-removal notifiers schedule background work that iterates conntrack entries and removes those whose NAT extension ifindex, and optionally reply destination address, match the removed resource. Work items hold the net namespace and module references until cleanup completes. Notifier registration is reference-counted so multiple clients share the same global notifier set.

## Dependencies
The file depends on IPv4/IPv6 address selection, netdevice and inet address notifiers, conntrack iteration cleanup, NAT extension storage, workqueues, net namespace reference tracking, and generic NAT setup.

## Integration points
MASQUERADE targets or nftables equivalents call the exported masquerade functions and notifier registration helpers. NAT core later applies packet mutations according to the setup performed here.

## Risks
Cleanup is deferred and bounded; if allocation fails or too many workers exist, stale conntracks rely on normal timeout. The notifier refcount must not underflow and must unregister IPv4/IPv6 notifiers symmetrically. IPv4 source-address selection can fail and drops the packet. Masquerade state depends on `nat->masq_index`, so missing NAT extension allocation weakens cleanup precision.

## Test/build signals
Runtime tests should cover IPv4 and IPv6 masquerade, device down cleanup, individual address removal cleanup, worker limit behavior, namespace teardown, and multiple users registering notifiers. Build coverage should include IPv6-enabled and IPv6-disabled configurations.
