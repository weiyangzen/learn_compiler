# Research: sources/linux/block/blk-ioprio.c

## Purpose
This file implements a block-cgroup policy that overrides or constrains the I/O priority class attached to bios. It gives administrators a cgroup-scoped alternative to `ioprio_set()`, including writeback I/O that inherits cgroup context.

## Important APIs/Data Structures
The main state is `struct ioprio_blkcg`, which stores `struct blkcg_policy_data` plus an enum `prio_policy`. The policy strings are published through `policy_name[]`, and the cgroup interface is the `prio.class` file backed by `ioprio_show_prio_policy()` and `ioprio_set_prio_policy()`. The externally used helper is `blkcg_set_ioprio(struct bio *bio)`, which rewrites `bio->bi_ioprio` according to the cgroup policy.

## Control Flow
At init, `ioprio_init()` registers `ioprio_policy` with blkcg. Per-cgroup allocation uses `ioprio_alloc_cpd()` with a default of `POLICY_NO_CHANGE`. Writes to `prio.class` parse a string through `sysfs_match_string()` and store the enum in the cgroup-private data. At I/O time, `blkcg_set_ioprio()` reads the current bio’s cgroup policy and either leaves the priority untouched, promotes non-RT bios to RT class, or clamps the class downward by taking the lower-priority of the bio’s existing class and the cgroup-selected class.

## Dependencies
The code depends on block-cgroup policy registration, kernfs cgroup file callbacks, and Linux `ioprio` class encoding macros. It also assumes bios already have a valid `bi_blkg` association when the helper runs.

## Integration Points
`blkcg_set_ioprio()` is the operational integration point for submit paths that want cgroup-driven priority assignment. The policy integrates with both default and legacy blkcg cftypes through the shared `prio.class` control file and influences downstream schedulers or drivers that honor `bio->bi_ioprio`.

## Risks
The policy is intentionally coarse because it only changes priority classes, not detailed scheduler-specific weights. The enum values overlap with `IOPRIO_CLASS_*` semantics in a slightly non-obvious way, especially for `POLICY_RESTRICT_TO_BE` and `POLICY_ALL_TO_IDLE`, so misuse could silently demote important traffic. There is also no locking around `prio_policy` updates beyond cgroup file serialization, which is fine for simple enum stores but means callers observe changes immediately without transition staging.

## Test/Build Signals
Build signals are successful `blkcg_policy_register()` / unregister() and export of `blkcg_set_ioprio()` when `CONFIG_BLK_CGROUP_IOPRIO` is enabled. Runtime signals include readable and writable `prio.class` files, visible changes in `bio->bi_ioprio` for writeback and direct I/O, and scheduler behavior that reflects RT, best-effort, or idle-class enforcement.
