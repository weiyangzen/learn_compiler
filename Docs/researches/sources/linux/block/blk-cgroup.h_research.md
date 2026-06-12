# Research: sources/linux/block/blk-cgroup.h

## Purpose
This header defines the private blk-cgroup core types and helper API used inside the block layer. It describes the blkcg, blkg, policy, and per-CPU iostat objects; declares the main management functions implemented in `blk-cgroup.c`; and provides the inline lookup, reference, delay, and traversal helpers that make blkcg practical on hot paths.

## Important APIs/Data Structures
- `struct blkcg_gq` is the per-(blkcg, request_queue) association object, carrying queue links, parent linkage, reference counting, iostat state, per-policy data slots, async bio work items, and delay/throttling state.
- `struct blkcg` is the per-cgroup block-controller object, holding the cgroup css, lock, online pinning, congestion count, radix-tree lookup table for blkgs, per-policy cpd pointers, and per-CPU pending-iostat lists.
- `struct blkg_policy_data`, `struct blkcg_policy_data`, and `struct blkcg_policy` define the per-disk and per-cgroup extension points used by block I/O policies such as BFQ or ioprio.
- `blkg_lookup()`, `blkg_to_pd()`, `blkcg_to_cpd()`, `pd_to_blkg()`, `blkg_get()`, `blkg_tryget()`, and `blkg_put()` are the core lookup and lifetime helpers.
- The descendant iteration macros `blkg_for_each_descendant_pre` and `_post` provide hierarchy walks under RCU.
- `bio_issue_as_root_blkg()`, `blk_cgroup_mergeable()`, `blkcg_use_delay()`, `blkcg_unuse_delay()`, `blkcg_set_delay()`, and `blkcg_clear_delay()` are the key inline policy helpers used on submission and throttling paths.

## Control Flow
This header mostly defines relationships rather than executing them. A bio that enters blkcg-aware code is associated with a `blkcg_gq`, which points both to its `struct blkcg` and the target request queue, and may also point to a parent blkg in the cgroup hierarchy. Policies attach their private per-queue state through `blkg->pd[plid]` and their per-cgroup state through `blkcg->cpd[plid]`. Hot-path code uses `blkg_lookup()` under RCU or queue lock, optionally upgrades that lookup to a stable reference with `blkg_tryget()`, and may then walk ancestors with the descendant/parent structure or update throttling counters through the inline delay helpers. Configuration and policy management functions declared here handle the slower lifecycle work in the implementation file.

## Dependencies
The header includes the public `<linux/blk-cgroup.h>` and then pulls in cgroup, kthread, blk-mq, lockless-list, and block-internal declarations through `blk.h`. It assumes the presence of request, bio, gendisk, seq_file, percpu-ref, and per-cpu statistics infrastructure.

## Integration Points
`blk-cgroup.c` is the main implementation behind these declarations, but the header is used broadly across the block layer. `bio.c` includes it for association and accounting hooks, BFQ uses its policy and blkg types, and any queue-level blkcg policy reaches into the `pd` / `cpd` slots and traversal macros defined here.

## Risks
Because this is a private header, many helpers are thin inline wrappers over locking and RCU assumptions rather than defensive APIs. `blkg_lookup()` and `blkg_tryget()` are only safe under the documented critical sections, and the delay helpers rely on specific counter conventions such as negative `use_delay` meaning "externally managed fixed delay". Conditional compilation also replaces much of the interface with stubs when `CONFIG_BLK_CGROUP` is disabled, so callers must not rely on side effects in that build mode.

## Test/Build Signals
Build signals include successful compilation in both enabled and disabled blkcg configurations, because the header provides a full stubbed fallback API under `#else`. Runtime-facing signals from the declared helpers include valid root-blkg lookup, correct mergeability decisions that preserve cgroup boundaries, and stable congestion accounting through `blkcg_use_delay()` / `blkcg_unuse_delay()`.
