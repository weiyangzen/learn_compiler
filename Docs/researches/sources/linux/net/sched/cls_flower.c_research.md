# Research: sources/linux/net/sched/cls_flower.c

## Purpose
`cls_flower.c` implements the TC `flower` classifier, a general packet-field matcher built on flow dissector keys. It accepts netlink-described keys and masks, groups filters by common masks, classifies packets by dissecting only the requested fields, and integrates with TC actions, class binding, hardware offload, and classifier templates.

## Important APIs and Data Structures
- `cls_fl_ops` registers the classifier kind `"flower"` through `register_tcf_proto_ops()`.
- `struct fl_flow_key` is the normalized match key. It embeds flow dissector key structs for metadata, Ethernet, VLAN/CVLAN, IPv4/IPv6, ports, ICMP, ARP, MPLS, TCP, IP, tunnel keys/options, conntrack, hash, PPPoE, L2TPv3, IPsec, and CFM.
- `struct fl_flow_mask` stores a mask key, active byte range, per-mask `rhashtable` of filters, flow dissector, filter list, flags, and refcount.
- `struct cls_fl_head` owns the global mask hashtable, ordered mask list, hardware-filter list, and IDR of handles.
- `struct cls_fl_filter` stores user key, masked key, selected mask, TC extensions, class result, handle, flags, offload count, hardware list node, refcount, and deletion state.
- Key parsing helpers include `fl_set_key()`, `fl_set_key_val()`, protocol-specific helpers such as `fl_set_key_mpls()`, `fl_set_enc_opt()`, `fl_set_key_ct()`, `fl_set_key_flags()`, and `fl_set_key_cfm()`.
- Dump helpers mirror parsing through `fl_dump_key()` and protocol-specific dump functions.

## Control Flow
Initialization allocates `cls_fl_head`, initializes mask lists, IDR, and the top-level mask hashtable. `fl_change()` parses `TCA_OPTIONS`, allocates or replaces a filter, validates actions, binds classid, builds the key/mask, computes the active mask range, creates or references a shared mask, inserts the masked key into the per-mask hashtable, optionally offloads to hardware, and publishes the filter under `tp->lock`.

Classification iterates masks in order. For each mask it clears the masked range in a temporary skb key, initializes basic fields, dissects metadata, tunnel info, conntrack, hash, and packet headers, then looks up the masked key in the mask-specific hashtable. Port-range masks take a slower list-assisted path before the hashtable lookup. A found non-`skip_sw` filter copies `res` and runs `tcf_exts_exec()`.

Deletion removes the filter from its mask table, IDR, and list, updates mask refcounts, destroys hardware state, unbinds class state, and releases references. Classifier destruction deletes all filters, destroys the IDR, then defers hashtable/head cleanup through `tcf_queue_work()`.

## Dependencies
The file depends on kernel TC core APIs (`tcf_proto_ops`, `tcf_exts`, class binding, classifier flags), `rhashtable`, `idr`, flow dissector APIs, netlink attribute parsing, tunnel metadata helpers for Geneve/VXLAN/ERSPAN/GTP/PFCP, conntrack feature macros, and optional hardware offload callbacks.

## Integration Points
User space configures the classifier through `TCA_FLOWER_*` netlink attributes. TC action and policing state flows through `tcf_exts_*`. Hardware drivers receive `TC_SETUP_CLSFLOWER` requests for replace, destroy, stats, and template events. Chain templates use `.tmplt_create`, `.tmplt_destroy`, `.tmplt_reoffload`, and `.tmplt_dump`. `get_exts` exposes filter extensions by handle.

## Risks
The highest-risk areas are key/mask symmetry, nested tunnel-option length alignment, conntrack feature gating, and filter replacement races in the unlocked classifier path. Mask sharing relies on temporary hashtable insertion plus refcount handling; mistakes can leak masks or permit duplicate filter keys. Port-range lookup is special because packet keys do not naturally contain min/max values. Hardware offload flags must preserve `skip_sw` semantics and in-hardware counts. Dump paths must stay in lockstep with parse paths to avoid unrepresentable rules.

## Test/Build Signals
Build coverage requires `CONFIG_NET_CLS_FLOWER` and related optional protocol features for conntrack and tunnel keys. Runtime signals include successful `tc filter add ... flower ...`, `tc filter show` round trips, action execution, class binding, replacement/deletion by handle, template creation, and hardware-offload stats. Edge tests should cover malformed nested MPLS/tunnel options, port ranges, `skip_sw` without offload, and concurrent replace/delete retry paths.
