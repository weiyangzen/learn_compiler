# Research: sources/linux/net/xfrm/xfrm_policy.c

## Purpose

`xfrm_policy.c` implements the core Security Policy Database (SPD) side of Linux XFRM. It allocates, inserts, deletes, flushes, walks, migrates, and looks up `struct xfrm_policy` objects, then uses matching policies to build outbound `dst_entry` transformation bundles or to validate inbound/forwarded packets against a packet `sec_path`. It also owns per-network-namespace policy hash tables, inexact policy indexing, policy timers, XFRM dst cache behavior, protocol-family policy callbacks, XFRM interface callbacks, statistics/proc/sysctl initialization wiring, audit events, and policy migration helpers.

## Important APIs and Data Structures

- `struct xfrm_policy` is the central SPD object. This file manages its lifetime through `xfrm_policy_alloc()`, `xfrm_policy_destroy()`, `xfrm_policy_insert()`, `xfrm_policy_delete()`, `xfrm_policy_flush()`, `xfrm_policy_byid()`, `xfrm_policy_bysel_ctx()`, and policy walk helpers.
- `struct xfrm_pol_inexact_bin`, `struct xfrm_pol_inexact_node`, `struct xfrm_pol_inexact_key`, and `struct xfrm_pol_inexact_candidates` implement the inexact policy index used for wildcard or broad-prefix selectors that cannot use direct selector hash buckets.
- `net->xfrm.policy_bydst[dir]`, `net->xfrm.policy_byidx`, `net->xfrm.policy_all`, `net->xfrm.inexact_bins`, `net->xfrm.policy_count[]`, and `net->xfrm.policy_hthresh` are the per-netns policy stores and sizing controls.
- `struct xfrm_dst` is allocated from `xfrm_dst_cache` and wraps transformed `dst_entry` chains. `xfrm_bundle_create()`, `xfrm_bundle_lookup()`, `xfrm_lookup_with_ifid()`, and `xfrm_lookup_route()` are the key outbound route/bundle APIs.
- `struct xfrm_policy_afinfo` supplies family-specific routing, output, decode, blackhole, and dst-ops behavior. `xfrm_policy_register_afinfo()` installs defaults such as `xfrm_dst_check()`, `xfrm_mtu()`, `xfrm_neigh_lookup()`, and `xfrm_confirm_neigh()`.
- `struct xfrm_if_cb` is an RCU-protected callback vector used by XFRM interface integration.
- `struct xfrm_flow_keys` and `xfrm_session_dissector` describe the flow dissector keys used by session decoding.
- Exported policy APIs include `xfrm_selector_match()`, `__xfrm_dst_lookup()`, `xfrm_policy_alloc()`, `xfrm_policy_destroy()`, `xfrm_spd_getinfo()`, `xfrm_policy_hash_rebuild()`, `xfrm_policy_insert()`, `xfrm_policy_bysel_ctx()`, `xfrm_policy_byid()`, `xfrm_policy_flush()`, `xfrm_dev_policy_flush()`, `xfrm_policy_walk*()`, `xfrm_policy_delete()`, `xfrm_sk_policy_insert()`, `xfrm_lookup*()`, `__xfrm_decode_session()`, `__xfrm_policy_check()`, `__xfrm_route_forward()`, `xfrm_dst_ifdown()`, `xfrm_policy_register_afinfo()`, `xfrm_if_register_cb()`, audit helpers, and `xfrm_migrate()` when migration is configured.

## Control Flow

Policy insertion starts in `xfrm_policy_insert()`. The selector mark is sanitized, `net->xfrm.xfrm_policy_lock` is taken, and the policy is placed either in a direct selector hash bucket via `policy_hash_bysel()` or in the inexact tree/rhashtable path via `xfrm_policy_inexact_insert()`. Replacement preserves or generates the policy index, requeues packets from the old policy, bumps route generation IDs, links into `policy_all` and `policy_byidx`, starts the lifetime timer, and schedules hash growth if needed.

Exact lookup by selector or id uses `xfrm_policy_bysel_ctx()` and `xfrm_policy_byid()`. Delete-capable paths hold the policy, perform LSM deletion checks, unlink from all indexes with `__xfrm_policy_unlink()`, then kill the policy after dropping the global policy lock. Flush paths iterate `policy_all`, restart after each unlocked delete, audit deletions, and prune inexact bins after removals.

Inexact policies are grouped by netns, family, direction, type, and `if_id` in `xfrm_policy_inexact_table`. Broad selectors are inserted into an any-list, source tree, destination tree, or destination-with-source subtree depending on address/prefix specificity. Lookup builds up to four candidate lists: any:any, any:daddr, saddr:daddr, and saddr:any. `xfrm_policy_eval_candidates()` scans those ordered lists and returns the best priority/position match.

Outbound route lookup starts in `xfrm_lookup_with_ifid()`. It first checks socket policies, then falls back to global policy lookup unless disabled by route flags or empty policy counts. Matching policies are expanded with main/sub-policy handling, resolved to states by `xfrm_tmpl_resolve()`, and converted into an `xfrm_dst` chain by `xfrm_bundle_create()`. Missing larval states can create a dummy queued bundle, return `-EAGAIN`, or return `-EREMOTE` based on lookup flags and `sysctl_larval_drop`. Blocking policies return `-EPERM`; no-policy flows use the original route unless the per-netns default is block.

Inbound/forward policy validation starts at `__xfrm_policy_check()`. It decodes packet flow keys, selects policy direction, handles cached or skipped secpath verification, looks up the applicable policy, applies default-policy handling for no-policy cases, and compares policy templates against the packet's `sec_path`. It updates policy use time and rejects packets with ICMP/secpath feedback and XFRM MIB increments when policy, template, or secpath checks fail.

Initialization runs through `xfrm_init()` and the pernet `xfrm_net_ops`. Per-netns setup initializes locks, default policies, statistics, states, policy hash tables, sysctls, and NAT keepalive. Teardown reverses that order, flushes policy/state data, destroys hash tables, and prunes inexact bins after RCU grace periods.

## Dependencies

This file depends on core networking route/dst APIs, flow dissectors, RCU, hlist/rbtree/rhashtable, timers, workqueues, per-netns storage, Linux security hooks, audit hooks, XFRM state APIs, key-manager notification APIs, device offload fields, optional XFRM statistics, optional sub-policy, optional migration, optional ESP-in-TCP, and optional Mobile IPv6 support. It includes `xfrm_hash.h` for selector and state hash helpers and uses `net/xfrm.h` as its main shared contract.

## Integration Points

- XFRM user/key-manager code inserts, deletes, walks, migrates, and receives notifications for policies through the exported APIs in this file.
- Route output paths call `xfrm_lookup()`, `xfrm_lookup_route()`, or `xfrm_lookup_with_ifid()` to transform routes into XFRM bundles.
- Packet input and forwarding paths call `__xfrm_decode_session()`, `__xfrm_policy_check()`, and `__xfrm_route_forward()`.
- XFRM state resolution is delegated to state-side helpers such as `xfrm_tmpl_resolve()`, `xfrm_state_find()`, `xfrm_state_mtu()`, and migration state functions.
- Family modules register `xfrm_policy_afinfo`; XFRM interfaces register `xfrm_if_cb`; net devices interact through policy offload fields and device flush.
- Statistics and `/proc/net/xfrm_stat` are wired by `xfrm_statistics_init()` when `CONFIG_XFRM_STATISTICS` is enabled.

## Risks

- The inexact index is concurrency-sensitive: rhashtable, rbtrees, seqcounts, RCU, and the global policy spinlock must stay aligned. Prefix merge/reinsert bugs can silently hide or misorder policies.
- Policy ordering depends on priority and `pos`, with packet offload policies intentionally inserted at list heads. Any ordering change can alter policy selection semantics.
- Bundle lifetime validation relies on dst generation IDs, state genids, policy genids, route cookies, and cached MTU values. Missing one invalidation signal can leave stale transformed routes active.
- `xfrm_lookup_with_ifid()` has many ownership branches for `dst_orig`, `dst`, `xdst`, and held policies; error-path regressions are likely to show up as leaks or double releases.
- Inbound policy checks mix secpath state, offload exceptions, ICMP handling, and default-policy behavior. Small changes can become packet drops or unexpected bypasses.
- Several paths are conditional on build options, so coverage under one kernel configuration may miss sub-policy, offload, migration, audit, statistics, ESP-in-TCP, or IPv6-only behavior.
- The local source should be compiled before relying on it: this subset appears to contain rough duplicated/truncated fragments in nearby XFRM files, so a full build signal is important.

## Test/Build Signals

- Build with `CONFIG_XFRM`, IPv4, IPv6, and representative optional configs such as `CONFIG_XFRM_STATISTICS`, `CONFIG_XFRM_SUB_POLICY`, `CONFIG_XFRM_OFFLOAD`, `CONFIG_SECURITY_NETWORK_XFRM`, `CONFIG_AUDITSYSCALL`, and `CONFIG_XFRM_MIGRATE`.
- Exercise policy add/replace/delete/flush by selector and id, including exact selectors, wildcard selectors, broad IPv4/IPv6 prefixes, marks, `if_id`, security contexts, and device-offload policies.
- Exercise outbound route lookup for pass, block, transform, missing-state/acquire, queued dummy bundle, `xfrm_larval_drop`, ICMP lookup, and blackhole route fallback.
- Exercise inbound and forward policy checks with matching secpaths, missing policies, template mismatch, nested tunnels, transport-mode paths, packet offload exceptions, and default block/accept policy.
- Validate hash resize and inexact rebuild paths with many policies and changing hash thresholds.
- Validate namespace setup/teardown with repeated netns creation, policy/state churn, and RCU/workqueue flushing.
