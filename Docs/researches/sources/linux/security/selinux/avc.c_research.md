# Research: sources/linux/security/selinux/avc.c

## Purpose

`avc.c` implements the SELinux Access Vector Cache (AVC). The AVC caches access-vector decisions from the SELinux security server for `(source SID, target SID, target class)` tuples, performs fast permission checks, handles extended permissions, emits audit records, tracks cache statistics, and invalidates or updates cached decisions when policy notifications arrive.

## Important APIs/data structures

- `struct avc_entry` stores the source SID, target SID, target class, cached `struct av_decision`, and optional extended-permissions node.
- `struct avc_node` wraps an `avc_entry` in an RCU-protected hash-list node.
- `struct avc_xperms_node` stores `struct extended_perms` metadata and a list of `struct avc_xperms_decision_node`.
- `struct avc_xperms_decision_node` stores one `struct extended_perms_decision` and links it into the xperm decision list.
- `struct avc_cache` owns hash buckets, per-bucket spinlocks, LRU reclaim hint, active-node count, and latest policy notification sequence.
- `struct selinux_avc` combines the cache threshold and the global cache.
- `selinux_avc_init()`, `avc_init()`, `avc_get_cache_threshold()`, and `avc_set_cache_threshold()` initialize and tune the cache.
- `avc_has_perm_noaudit()`, `avc_has_perm()`, and `avc_has_extended_perms()` are the primary permission-check APIs.
- `avc_ss_reset()` flushes cached state after security-server reset or policy reload.
- `avc_add_callback()` registers policy-event callbacks.
- `avc_policy_seqno()` exposes the latest notification sequence number.

## Control flow

Initialization is split in two. `selinux_avc_init()` initializes bucket heads, locks, counters, and the default cache threshold. `avc_init()` creates slab caches for AVC nodes and extended-permission nodes/data.

The normal permission path starts in `avc_has_perm_noaudit()`. It validates that requested permissions are nonzero, takes an RCU read lock, and looks up an `avc_node` by hash of source SID, target SID, and class. On a hit, it copies the cached decision and checks whether requested bits are allowed. On a miss, it calls `avc_perm_nonode()`, which computes a fresh decision through `security_compute_av()`, inserts it into the cache with `avc_insert()`, and applies denial handling.

`avc_has_perm()` wraps `avc_has_perm_noaudit()` and then calls `avc_audit()` to emit any required audit record. The slower audit path, `slow_avc_audit()`, formats permissions using `secclass_map`, resolves SID contexts through `security_sid_to_context()`, records invalid raw contexts when available, and emits a tracepoint with `trace_selinux_audited()`.

Extended permission checks run through `avc_has_extended_perms()`. After the regular AVC lookup or compute step, it checks whether extended permissions exist for the node. If a specific driver/base-permission decision is missing but the xperm metadata says it may exist, the function temporarily drops RCU, calls `security_compute_xperms_decision()`, retakes RCU, and asks `avc_update_node()` to add the computed xperm decision. It then tests the specific xperm bit, applies denial handling, and audits with xperm-aware audit masks.

Cache insertion and updates are copy-and-replace. `avc_insert()` rejects stale decisions by comparing sequence numbers with `latest_notif`, allocates a node, copies the decision and xperms, locks the target bucket, and either replaces an existing matching node or inserts at the bucket head. `avc_update_node()` similarly allocates a new node, copies the old decision, mutates allowed/audit bits or extended permissions according to the callback event, and replaces the original under the bucket lock.

Invalidation flows through `avc_flush()` and `avc_ss_reset()`. Flush walks all buckets under per-bucket locks, deleting nodes through RCU. Reset flushes the cache, invokes registered reset callbacks, and updates `latest_notif` to the supplied policy sequence.

## Dependencies

The file uses kernel infrastructure for slab caches, RCU, spinlocks, atomics, hlist/list containers, per-CPU stats, audit buffers, network/socket metadata, and tracepoints. It includes SELinux headers `"avc.h"`, `"avc_ss.h"`, `"classmap.h"`, and `"hash.h"`.

It depends on security-server functions and helpers such as `security_compute_av()`, `security_compute_xperms_decision()`, `security_sid_to_context()`, `security_sid_to_context_inval()`, `security_xperm_test()`, `security_xperm_set()`, and `enforcing_enabled()`.

Compile-time behavior is shaped by `CONFIG_SECURITY_SELINUX_AVC_HASH_BITS` for bucket count and `CONFIG_SECURITY_SELINUX_AVC_STATS` for per-CPU statistics.

## Integration points

The AVC is the fast-path permission cache used by SELinux hook implementations elsewhere in the SELinux subsystem. Those hooks call `avc_has_perm()`, `avc_has_perm_noaudit()`, or `avc_has_extended_perms()` to check access between SIDs.

The file integrates with selinuxfs through cache threshold and hash-stat helpers, with audit through `common_lsm_audit()`, with tracepoints through `<trace/events/avc.h>`, and with policy reload/reset logic through callbacks and sequence tracking.

Generated class mappings are used indirectly through `secclass_map` from `classmap.h`; audit output relies on class names and permission names matching the policy class map.

## Risks

Concurrency is the largest risk. Lookups are RCU-protected while updates use per-bucket spinlocks and copy-and-replace nodes. Any change to node lifetime, xperm copying, or delete/replace order can introduce stale reads, leaks, or use-after-free bugs.

Sequence-number handling prevents stale decisions from being inserted after revocation. Weakening `avc_latest_notif_update()` or missing sequence checks would risk allowing outdated policy decisions to remain cached.

Extended permission handling is subtle because it mixes cached base decisions, on-demand xperm decisions, RCU unlock/relock windows, and per-permission partial copies. Incorrect driver/base-permission matching can grant or deny ioctl-like permissions incorrectly.

Denial handling intentionally grants and caches permissive-mode denials unless strict checking or enforcing policy requires `-EACCES`. Changes to `avc_denied()` can alter SELinux enforcing/permissive semantics.

Audit formatting indexes `secclass_map[sad->tclass - 1]`; invalid class values are guarded in `slow_avc_audit()`, and preserving that guard matters.

## Test/build signals

Build signals include successful compilation with different `CONFIG_SECURITY_SELINUX_AVC_HASH_BITS` values and with `CONFIG_SECURITY_SELINUX_AVC_STATS` both enabled and disabled.

Runtime signals include cache hit/miss statistics, valid `/sys/fs/selinux/avc/cache_stats` and hash stats when exposed, correct auditing of granted and denied accesses, successful policy reloads that flush stale cache entries, and correct behavior in enforcing and permissive modes.

Targeted stress should include concurrent permission checks during policy reload, extended permission checks for multiple drivers/base permissions, cache threshold reclaim behavior, audit output for invalid contexts, and fault-injection around slab allocation to verify update and insert cleanup paths.
