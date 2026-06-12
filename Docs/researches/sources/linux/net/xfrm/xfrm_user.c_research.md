# Research: sources/linux/net/xfrm/xfrm_user.c

## Purpose
This file is the NETLINK_XFRM user-space control plane for the Linux XFRM/IPsec engine. It accepts netlink requests for security associations, policies, replay/aevent state, SPI allocation, migration, defaults, flushes, and diagnostic dumps, validates the user ABI, translates request attributes into `struct xfrm_state` and `struct xfrm_policy`, and emits multicast notifications back to key managers and subscribers.

## Important APIs/Data Structures
Key exported ABI tables are `xfrm_msg_min[]`, which defines minimum payload sizes per `XFRM_MSG_*`, and `xfrma_policy[]`, which defines netlink attribute validation for `XFRMA_*`. The internal `xfrm_dispatch[]` table maps message types to `.doit`, `.start`, `.dump`, `.done`, and optional policy overrides. Major object paths are `xfrm_state_construct()`, `xfrm_add_sa()`, `xfrm_del_sa()`, `xfrm_get_sa()`, `xfrm_policy_construct()`, `xfrm_add_policy()`, `xfrm_get_policy()`, `xfrm_flush_sa()`, and `xfrm_flush_policy()`. The notification side is routed through `struct xfrm_mgr netlink_mgr`, with callbacks for state notifications, acquire, compile_policy, policy notifications, reports, migrate, mappings, and liveness.

## Control Flow
Inbound traffic enters `xfrm_netlink_rcv()`, takes the per-net `xfrm_cfg_mutex`, and invokes `netlink_rcv_skb()` with `xfrm_user_rcv_msg()`. The receiver checks `CAP_NET_ADMIN`, handles compat translation when needed, dispatches dump requests through `netlink_dump_start()`, parses attributes with `nlmsg_parse_deprecated()`, rejects attributes that are not valid for the selected message, and calls the selected operation from `xfrm_dispatch[]`. SA creation validates algorithms, replay/ESN, marks, offload, secctx, mode, and lifetime fields before installing with XFRM core APIs. Policy creation validates direction/type/template arrays, constructs an `xfrm_policy`, and inserts or updates it. Outbound kernel events are formatted by `build_*()` helpers into skb netlink messages and multicast to `XFRMNLGRP_*` groups.

## Dependencies
The file depends on netlink, per-net namespace state, XFRM core APIs in `<net/xfrm.h>`, crypto algorithm lookup, LSM security contexts, socket buffers, uaccess, IPv4/IPv6 address families, PF_KEY/IPsec structs, and optional IPv6/compat support. It allocates with `GFP_KERNEL` for request construction paths and `GFP_ATOMIC` for notification paths where sleepability is constrained.

## Integration Points
It registers per-network-namespace netlink sockets with `register_pernet_subsys()` and `netlink_kernel_create()`, then registers `netlink_mgr` with `xfrm_register_km()`. User-space tools such as IPsec key managers and `ip xfrm` communicate through `NETLINK_XFRM`. The file also integrates with XFRM policy compilation for socket options via `xfrm_compile_policy()`, with hardware offload via `xfrm_dev_offload`, and with LSM labels through secctx copy helpers.

## Risks
The main risk is ABI validation: malformed attribute lengths, replay windows, algorithm key lengths, template counts, direction/type values, and compat-translated messages must be rejected before state reaches XFRM core. Notification sizing is another risk because skb builders must exactly match the optional attributes they later emit. Concurrency risks are mitigated by `xfrm_cfg_mutex`, RCU for the per-net netlink socket pointer, and per-object XFRM references, but any new path must preserve those ownership rules. Redaction in `copy_to_user_auth()` can hide keys when requested; regressions there could expose secrets.

## Test/Build Signals
Build coverage is from the networking XFRM object/module build and exported `xfrm_msg_min`/`xfrma_policy` consumers. Runtime signals include successful `NETLINK_XFRM` socket initialization, `ip xfrm state|policy` add/get/delete/dump operations, SA/policy flushes, migration and aevent operations, and multicast notifications on `XFRMNLGRP_SA`, `XFRMNLGRP_POLICY`, `XFRMNLGRP_EXPIRE`, `XFRMNLGRP_AEVENTS`, `XFRMNLGRP_ACQUIRE`, `XFRMNLGRP_REPORT`, and `XFRMNLGRP_MAPPING`. Negative tests should exercise invalid netlink attributes, missing ESN data, invalid directions, unauthorized callers, and compat requests.
