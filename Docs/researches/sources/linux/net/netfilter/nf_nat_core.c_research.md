# Research: sources/linux/net/netfilter/nf_nat_core.c

## Purpose
`nf_nat_core.c` is the core NAT engine. It allocates unique translated tuples, tracks source NAT bindings, installs NAT hook fanout per protocol family and namespace, applies NAT setup to conntracks, performs packet NAT dispatch, supports ctnetlink NAT parsing, and registers NAT extension hooks for conntrack, helpers, XFRM, and BPF.

## Important APIs/data structures
- `nf_nat_bysource` is an extra source-hash table used to reuse source mappings.
- `struct nat_net` stores per-net NAT hook operations and user counts by protocol family.
- `nf_nat_setup_info()` computes and installs NAT reply tuple state.
- `nf_nat_packet()` applies packet manipulation for an initialized NAT conntrack.
- `nf_nat_inet_fn()` is the generic NAT hook body used by IPv4/IPv6 protocol wrappers.
- `nf_nat_register_fn()` and `nf_nat_unregister_fn()` manage per-hook user callbacks behind NAT hook arrays.
- `nat_hook` publishes NAT services to conntrack core, including netlink NAT setup parsing and optional XFRM session decoding.

## Control flow
NAT setup rejects confirmed conntracks and duplicate initialization, inverts the current reply tuple, computes a unique new tuple, alters the reply tuple if needed, adds sequence-adjust extension for helpers, stores source NAT entries in the bysource hash, and marks NAT done bits. Tuple selection first tries existing compatible source mappings, then picks an IP in range, then searches bounded protocol identifier or port candidates, with special handling for ICMP, GRE, TCP/UDP/SCTP, randomization, offsets, and late TCP time-wait eviction.

The generic hook obtains conntrack state, skips untracked or VRF postrouting packets, invokes registered NAT rules for new or related flows until NAT is initialized, installs a null binding if no rule initializes NAT, checks output-interface changes, and calls `nf_nat_packet()` for actual skb mutation. Registration creates per-family hook ops lazily, attaches raw hook entries per hook number, and unregisters them when the user count reaches zero.

## Dependencies
The file depends on conntrack core, zones, helper expectations, sequence adjustment, netlink conntrack, XFRM, siphash/jhash, raw Netfilter hook-entry insertion from `nf_internals.h`, NAT packet manipulation from `nf_nat_proto.c`, and BPF NAT registration from `nf_nat_bpf.c`.

## Integration points
Protocol hook wrappers in `nf_nat_proto.c` register through `nf_nat_register_fn()`. NAT targets, nftables NAT expressions, OVS/TC NAT, masquerade, redirect, and helpers all use `nf_nat_setup_info()` or related exported helpers. Conntrack cleanup calls `remove_nat_bysrc` from `nat_hook`.

## Risks
Tuple uniqueness is race-prone by nature; final conntrack confirmation remains the last collision guard. The source hash must be cleaned before table teardown, especially for null bindings on module unload. Hook registration uses RCU-protected raw hook arrays and per-net user counts; mismatched register/unregister can leak hooks. Output-interface changes after NAT setup cause conntrack kill/drop, which is necessary but can be surprising. Time-wait eviction is intentionally destructive and must avoid offloaded entries.

## Test/build signals
Build coverage should include IPv4, IPv6, ctnetlink, helpers, XFRM, BPF, GRE/PPTP, and SCTP options. Runtime tests should cover SNAT, DNAT, null bindings, port range exhaustion, random and offset ranges, namespaces, unregister cleanup, ctnetlink-created NAT entries, helper expectations, and module unload with active NAT conntracks.
