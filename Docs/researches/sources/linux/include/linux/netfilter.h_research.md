# Research: sources/linux/include/linux/netfilter.h

## Purpose
`netfilter.h` is the in-kernel interface for packet filtering hooks, hook registration, netfilter socket options, NAT callback indirection, connection-tracking glue, and defragmentation hooks. It provides both the active netfilter path and stubbed helpers when `CONFIG_NETFILTER` or conntrack is disabled.

## Important APIs/Data Structures
- `struct nf_hook_state` carries hook number, protocol family, input/output devices, socket, namespace, and continuation callback.
- `nf_hookfn` is the signature for hook functions, and `struct nf_hook_ops` describes registered hooks with callback, device, private data, family, hook number, type, and priority.
- `struct nf_hook_entry` and `struct nf_hook_entries` are the fast-path compiled hook arrays used under RCU; `nf_hook_entries_get_hook_ops()` locates the trailing original ops array used on updates.
- `struct nf_sockopt_ops` registers setsockopt/getsockopt ranges for a protocol family.
- `struct nf_nat_hook`, `struct nf_ct_hook`, `struct nfnl_ct_hook`, and `struct nf_defrag_hook` are RCU-published callback tables for optional NAT, conntrack, ctnetlink, and defrag modules.
- Address helpers `nf_inet_addr_cmp()` and `nf_inet_addr_mask()` operate on `union nf_inet_addr`.

## Control Flow
Packet paths call `NF_HOOK()` or `NF_HOOK_COND()`. These call `nf_hook()`, which optionally skips work via static keys, takes an RCU read lock, selects the hook array from the network namespace by protocol family, initializes `nf_hook_state`, and dispatches to `nf_hook_slow()` if hooks exist. A return value of `1` means the packet is accepted and the caller should invoke `okfn`; the wrappers perform that continuation call. List processing uses `NF_HOOK_LIST()` and `nf_hook_slow_list()`. With `CONFIG_NETFILTER` disabled, the wrappers directly call `okfn` or return pass-through values.

## Dependencies
This header depends on skb, network namespace, static key, device, socket pointer, module, netfilter definition, and flow headers. Conntrack support is conditional on `CONFIG_NF_CONNTRACK`, and NAT dispatch is conditional on `CONFIG_NF_NAT`. It also includes `linux/netdevice.h`, making hook state and registration tied to network device objects.

## Integration Points
The APIs are consumed by IPv4, IPv6, ARP, bridge, and netdev hook call sites; nftables/iptables modules register `nf_hook_ops`; NAT and conntrack modules publish RCU callback tables; ctnetlink uses `nfnl_ct_hook`; defrag modules register per-family enable/disable hooks. `NF_DROP_REASON()` integrates netfilter verdict encoding with skb drop reasons.

## Risks
Hook arrays are RCU-managed and priority ordered, so registration/unregistration bugs can cause stale callback access or wrong policy order. Verdict return values combine accept, drop, queue, stolen, and encoded errno semantics; callers must distinguish `1` pass-through from consumed packets. Conditional stubs can hide missing dependencies in minimal configs. Address helpers use architecture-dependent unaligned access assumptions for the fast path.

## Test/Build Signals
Build coverage should include `CONFIG_NETFILTER=n`, `CONFIG_NETFILTER=y`, jump labels, conntrack, NAT, ARP, and bridge families. Runtime signals include hook registration/unregistration tests, packet traversal through IPv4/IPv6 hooks, NAT session decode callbacks, conntrack attach/destroy paths, and drop-reason accounting for `NF_DROP_REASON()`.
