# Research: sources/linux/net/core/lwtunnel.c

## Purpose
`lwtunnel.c` is the generic lightweight tunnel infrastructure. It stores registered encapsulation operation tables, validates route encap types, builds and frees per-route LWT state, serializes state to netlink, compares state, and dispatches input/output/xmit packet processing through the selected encap implementation.

## Important APIs/Data Structures
Exported APIs include `lwtunnel_state_alloc()`, `lwtunnel_encap_add_ops()`, `lwtunnel_encap_del_ops()`, `lwtunnel_build_state()`, `lwtunnel_valid_encap_type()`, `lwtunnel_valid_encap_type_attr()`, `lwtstate_free()`, `lwtunnel_fill_encap()`, `lwtunnel_get_encap_size()`, `lwtunnel_cmp_encap()`, `lwtunnel_output()`, `lwtunnel_xmit()`, and `lwtunnel_input()`. It also exports static key `nf_hooks_lwtunnel_enabled`.

The main registry is `lwtun_encaps[]`, an RCU-read-mostly array indexed by `enum lwtunnel_encap_types` and containing `struct lwtunnel_encap_ops` pointers.

## Control Flow
Encap providers call `lwtunnel_encap_add_ops()` to install an operation table with `cmpxchg()` and `lwtunnel_encap_del_ops()` to remove it, followed by `synchronize_net()`. `lwtunnel_build_state()` validates the encap type, RCU-loads ops, takes the provider module reference, calls its `build_state()`, and releases the module reference on build failure.

Validation checks reject `LWTUNNEL_ENCAP_NONE` and out-of-range types. With module support, `lwtunnel_valid_encap_type()` can request `rtnl-lwt-*` modules for encap types that have autoload names. Attribute validation walks multipath nexthop attributes and validates any `RTA_ENCAP_TYPE`.

Freeing state calls provider `destroy_state()` if present and uses `kfree_rcu()` for destroyable state; otherwise it frees immediately, then puts the owner module. Fill/size/compare helpers dispatch to provider callbacks under RCU.

Packet dispatch functions validate recursion limits and skb dst, reject missing or unsupported ops with skb drops, and call provider output/xmit/input callbacks under RCU while incrementing/decrementing transmit recursion. Output and xmit disable bottom halves; input asserts softirq context.

## Dependencies
The file depends on lwtunnel and rtnetlink types, module ownership, RCU, skb/dst state, netdevice recursion tracking, netlink attributes, multipath nexthop parsing, static keys, and module autoloading when enabled.

## Integration Points
Encapsulation providers such as BPF register `struct lwtunnel_encap_ops` here. Route netlink code uses the validation, build, fill, size, and compare helpers for LWT route attributes. IP output/input paths call `lwtunnel_output()`, `lwtunnel_xmit()`, or `lwtunnel_input()` when a dst carries LWT state.

## Risks
The ops registry is lockless for readers and `cmpxchg`-based for writers; providers must not unregister while references can still run without following the expected synchronize/module lifetime. Packet dispatch drops skbs on many errors, so return-code contracts must remain clear. Recursion protection is essential for tunnels that re-enter output. `lwtstate_free()` indexes `lwtun_encaps[lws->type]` directly, assuming state type was previously valid and provider ops remain available through module ownership.

## Test/Build Signals
Build/link signals are the many exported GPL symbols and the static key export. Runtime validation should cover provider add/delete, duplicate registration, module autoload names, invalid encap types, multipath attribute validation, build failure module-put behavior, state fill/size/compare with missing callbacks, packet output/xmit/input with no dst, recursion-limit drops, and provider return-code propagation.
