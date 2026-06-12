# Research: sources/linux/net/netfilter/nfnetlink_cttimeout.c

## Purpose
`nfnetlink_cttimeout.c` manages named conntrack timeout policies through nfnetlink and exposes hooks so conntrack can attach those policies to flows. It also supports reading and setting protocol default timeout data through protocol-specific timeout serializers.

## Important APIs/Data Structures
- `struct ctnl_timeout` contains list nodes, RCU/free-list state, refcount, name, and trailing `struct nf_ct_timeout`.
- `struct nfct_timeout_pernet` stores active timeout policies and a pre-exit free list per net namespace.
- `cttimeout_cb[]` registers NEW, GET, DELETE, DEFAULT_SET, and DEFAULT_GET callbacks.
- `hooks` implements `timeout_find_get` and `timeout_put` for `nf_ct_timeout_hook`.

## Control Flow
NEW validates name, L3 protocol, L4 protocol, and nested timeout data. If replacing, it only updates policies of the same protocol kind. Creation allocates enough space for the protocol's timeout object, parses nested attributes through `l4proto->ctnl_timeout`, and adds the policy to the per-net RCU list. GET dumps or unicasts policies. DELETE removes unused objects and calls `nf_ct_untimeout()` to detach from connections. DEFAULT_GET selects pernet protocol timeout arrays and serializes them back to userspace.

## Dependencies
The module depends on nfnetlink, conntrack core, L4 protocol timeout ops, conntrack timeout extension hooks, pernet storage, RCU lists, and module/refcount infrastructure.

## Integration Points
Conntrack code consults `nf_ct_timeout_hook` to resolve named policies. The module installs that hook during init and clears it during exit. `nf_ct_iterate_destroy(untimeout, NULL)` clears timeout pointers from existing conntracks on module removal.

## Risks
Protocol timeout parsing is delegated to L4 protocol ops, so malformed nested data must be rejected there. Deletion is blocked by active references. Network namespace pre-exit removes policies from visible lists before final exit detaches them and frees references. Module reference accounting is tied to timeout object lifetime.

## Test/Build Signals
Useful checks include create/replace with same and different protocols, dump/get/delete, busy deletion, default get/set for TCP/UDP/ICMP/GRE/SCTP depending on config, namespace teardown, and module unload while conntracks may reference timeout extensions.
