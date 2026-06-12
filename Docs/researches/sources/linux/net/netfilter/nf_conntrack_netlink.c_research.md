# Research: sources/linux/net/netfilter/nf_conntrack_netlink.c

## Purpose
`nf_conntrack_netlink.c` exposes conntrack table and expectation table operations through nfnetlink. It serializes conntrack state to netlink attributes, parses user-provided attributes to query/create/change/delete conntracks and expectations, emits conntrack and expectation events, reports statistics, and optionally provides glue for passing conntrack state through netfilter queue paths.

## Important APIs/Data Structures
- `struct ctnetlink_list_dump_ctx` tracks dump progress for dying/unconfirmed lists.
- Dump helpers serialize tuples, zones, status, timeout, protoinfo, helper info, counters, timestamps, marks, labels, master tuple, sequence adjustment, SYNPROXY state, IDs, use counts, and extension info.
- `struct ctnetlink_filter` and `struct ctnetlink_filter_u32` hold dump/flush filters for family, zone, original/reply tuple fields, mark, and status.
- Netlink attribute policies `ct_nla_policy`, `exp_nla_policy`, protocol policies, filter policies, NAT policies, seqadj policy, and synproxy policy validate UAPI payloads.
- Conntrack operations are routed by `ctnl_cb[]`: new/update, get/dump, delete/flush, counter-zero get, CPU/global stats, dying dump, and unconfirmed dump.
- Expectation operations are routed by `ctnl_exp_cb[]`: get/dump, new/update, delete/flush, and expectation CPU stats.
- `ctnl_subsys` and `ctnl_exp_subsys` register the conntrack and conntrack-expect nfnetlink subsystems.
- With `CONFIG_NF_CONNTRACK_EVENTS`, `ctnl_notifier` emits conntrack and expectation multicast events.

## Control Flow
- Initialization registers the conntrack and expectation nfnetlink subsystems, registers per-net notifier operations, and optionally installs `nfnl_ct_hook` glue. Exit reverses that order and synchronizes RCU.
- Dump flow: `ctnetlink_get_conntrack()` starts `ctnetlink_dump_table()` for `NLM_F_DUMP`. Filters are allocated in `ctnetlink_start()`, table buckets are walked under conntrack locks, expired entries are deferred for cleanup, and each matching original-direction entry is serialized by `ctnetlink_fill_info()`.
- Single get/delete flow: tuple and zone attributes are parsed, `nf_conntrack_find_get()` locates the entry, optional ID checks disambiguate stale userspace handles, and the entry is serialized or deleted.
- Flush flow: delete without a single tuple builds an optional filter and calls `nf_ct_iterate_cleanup_net()` through `ctnetlink_flush_conntrack()`.
- New/update flow: `ctnetlink_new_conntrack()` parses original and reply tuples, looks up existing state, creates a new conntrack on `NLM_F_CREATE`, or mutates an existing one unless `NLM_F_EXCL` is set. Changes can include helper data, timeout, status, protoinfo, mark, sequence adjustment, SYNPROXY, and labels. NAT setup and master assignment are limited to new conntracks.
- Event flow: conntrack events choose NEW/UPDATE/DELETE message types and multicast groups, serialize relevant attributes based on event bits, and send through `nfnetlink_send()`. Expectation events do the same for expectation new/delete.
- Expectation flow: expectation dumps walk the global expectation hash or one master conntrack's expectation list. New expectations require tuple, mask, and master tuple; the master conntrack must have a helper; optional helper assignment, class, flags, NAT, and expectation callback name are parsed before `nf_ct_expect_related_report()`.
- Statistics flow serializes per-CPU conntrack counters, global table count/max, and per-CPU expectation counters.

## Dependencies
- Conntrack core table, tuple, zones, expectations, helper, events, labels, accounting, timestamps, sequence adjustment, SYNPROXY, L4 protocol, and NAT hook APIs.
- nfnetlink core APIs for subsystem registration, callbacks, dumps, unicast, and multicast notifications.
- Netlink attribute parsing/serialization helpers and UAPI definitions from `nfnetlink_conntrack.h`.
- Optional compile-time dependencies: `CONFIG_NF_CONNTRACK_EVENTS`, `CONFIG_NF_CONNTRACK_MARK`, `CONFIG_NF_CONNTRACK_LABELS`, `CONFIG_NF_CONNTRACK_SECMARK`, `CONFIG_NF_NAT`, and `CONFIG_NETFILTER_NETLINK_GLUE_CT`.

## Integration Points
- User space tools such as conntrack management utilities communicate with this file through `NFNL_SUBSYS_CTNETLINK` and `NFNL_SUBSYS_CTNETLINK_EXP`.
- Protocol-specific L4 conntrack modules integrate through `tuple_to_nlattr`, `nlattr_to_tuple`, `to_nlattr`, and `from_nlattr` callbacks.
- Conntrack helpers integrate through helper name dumping/parsing and helper-specific `to_nlattr`/`from_nlattr` callbacks.
- NAT integration happens through `nf_nat_hook->parse_nat_setup()` for conntrack creation and through expectation NAT attributes for expected flows.
- Label integration calls `nf_connlabels_replace()` when `CTA_LABELS` is present.
- Per-network event notifier registration connects conntrack core events to nfnetlink multicast groups.
- Optional glue hook allows nfqueue paths to build, parse, attach expectations, and sequence-adjust conntrack state via netlink attributes.

## Risks
- This is a broad UAPI surface that can mutate live conntrack state; policy validation and feature gating must remain strict to prevent inconsistent kernel state.
- Tuple parsing, zone parsing, and ID checks are critical for avoiding accidental operations on the wrong flow, especially after hash resize or pointer reuse.
- Dump iteration must balance locking, RCU, refcounts, and skb size limits. Resume IDs are used to continue dumps after partial skb fills.
- Existing conntracks intentionally reject NAT and master changes; allowing those later would risk corrupting already-confirmed flow semantics.
- Event allocation uses atomic context in notifier paths and degrades to ENOBUFS signaling; consumers must tolerate lost notifications.
- Expectation creation depends on the master having a helper and on helper class limits; bad userspace input should fail cleanly without leaking expectation references or timers.
- Optional configuration branches can hide bugs unless tested across feature matrices with NAT, labels, marks, events, secmark, and glue enabled/disabled.

## Test/Build Signals
- Build should cover minimal and feature-rich netfilter configurations because many attributes are conditional.
- UAPI tests should create, get, dump, update, and delete conntracks for IPv4 and IPv6, including zones, marks, labels, protoinfo, timeouts, and filtered dumps.
- Expectation tests should create expectations from helper-backed masters, dump global and per-master expectations, update timeouts, delete by tuple/ID, and flush by helper name.
- NAT tests should validate `CTA_NAT_SRC`, `CTA_NAT_DST`, and expectation NAT attributes when NAT is enabled and should return `-EOPNOTSUPP` when NAT is unavailable.
- Event tests should subscribe to conntrack and expectation groups and verify NEW, UPDATE, RELATED, DESTROY, and expectation NEW/DELETE messages include expected attributes.
- Stress tests should exercise large table dumps during expiry, hash resize, and concurrent deletion to validate resume and refcount handling.
