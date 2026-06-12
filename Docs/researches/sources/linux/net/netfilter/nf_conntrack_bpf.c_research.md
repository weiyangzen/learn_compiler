# Research: sources/linux/net/netfilter/nf_conntrack_bpf.c

## Purpose
`nf_conntrack_bpf.c` exposes unstable conntrack kfuncs to XDP and TC-BPF programs. It lets BPF programs allocate, look up, insert, release, and modify conntrack entries using BTF-typed `struct nf_conn` pointers with verifier-managed reference lifetimes.

## Important APIs/Data Structures
`struct bpf_ct_opts` carries net namespace selection, error reporting, layer-4 protocol, tuple direction, zone ID/direction, and reserved bytes. `bpf_nf_ct_tuple_parse()` converts `struct bpf_sock_tuple` into `struct nf_conntrack_tuple` for IPv4 or IPv6 TCP/UDP.

The kfuncs are `bpf_xdp_ct_alloc()`, `bpf_xdp_ct_lookup()`, `bpf_skb_ct_alloc()`, `bpf_skb_ct_lookup()`, `bpf_ct_insert_entry()`, `bpf_ct_release()`, `bpf_ct_set_timeout()`, `bpf_ct_change_timeout()`, `bpf_ct_set_status()`, and `bpf_ct_change_status()`. `register_nf_conntrack_bpf()` registers them for XDP and SCHED_CLS and installs `nfct_btf_struct_access` so verifier writes to `struct nf_conn` are constrained.

## Control Flow
Allocation and lookup validate option size, reserved fields, protocol, netns ID, tuple length, and zone parameters. Allocation builds original and reply tuples, optionally resolves a net namespace by ID, initializes the zone, allocates an unconfirmed conntrack, clears protocol state, and sets a default timeout. Lookup builds an original tuple, resolves namespace and zone, calls `nf_conntrack_find_get()`, stores the matched direction in opts, and returns a referenced conntrack.

`bpf_ct_insert_entry()` converts an acquired `nf_conn___init` into a confirmed entry, adjusts relative timeout, sets confirmed status, calls `nf_conntrack_hash_check_insert()`, and either returns a referenced inserted entry or frees on failure. Release calls `nf_ct_put()`. Timeout/status kfuncs delegate to conntrack core validation helpers.

## Dependencies
The file depends on BPF verifier/BTF/kfunc infrastructure, XDP and skb context layouts, net namespace lookup by ID, conntrack allocation/lookup/insert/free helpers, zones, timeout/status helpers, and the global `nf_conn_btf_access_lock`.

## Integration Points
This is the BPF-facing integration layer for conntrack core. It registers kfunc IDs for XDP and TC classifiers, maps BPF tuples into kernel tuples, enforces verifier reference annotations, and shares status/timeout mutation logic with ctnetlink and conntrack core.

## Risks
The API is explicitly unstable, but verifier guarantees are still critical: acquired references must be released or transferred, only allowed fields may be written, and uninserted entries must not leak. Net namespace lookup must pair `get_net_ns_by_id()` with `put_net()`. Zone option backward compatibility depends on accepting both 12-byte and 16-byte option layouts. Status changes must reject unchangeable bits. The source contains a duplicated verifier log line in the denied-write path.

## Test/Build Signals
Build coverage requires BPF kfunc, BTF, XDP, TC, and conntrack support. Runtime tests should verify tuple-size/protocol validation, namespace selection, zone IDs and directions, lookup miss error reporting, allocation plus insertion lifecycle, verifier rejection of leaked references and disallowed writes, timeout/status mutation results, and cleanup resetting the BTF access hook.
