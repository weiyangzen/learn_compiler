# Research: sources/linux/net/sched/cls_fw.c

## Purpose
`cls_fw.c` implements the TC `"fw"` classifier, which maps `skb->mark` values to TC classes and actions. It supports an old classid-from-mark behavior when no explicit filter table is present, and a modern explicit hashtable of mark filters with optional masks, input-device matching, class binding, and TC extensions.

## Important APIs and Data Structures
- `cls_fw_ops` registers classifier kind `"fw"`.
- `struct fw_head` stores the global mark mask and 256 hash buckets.
- `struct fw_filter` stores the mark id, result class, optional input ifindex, TC extensions, owning proto, and deferred RCU work.
- `fw_hash()` folds a mark handle into the fixed 256-bucket table.
- `fw_policy` defines accepted netlink options: `TCA_FW_CLASSID`, `TCA_FW_INDEV`, and `TCA_FW_MASK`.

## Control Flow
`fw_init()` intentionally does not allocate a head so the old mark-to-class mode remains available. During classification, if a head exists, `fw_classify()` masks `skb->mark`, scans the matching bucket, checks id equality and input device, then executes extensions. If no head exists, it falls back to the legacy behavior by using `skb->mark` as a classid when the block is not shared and the major handle matches the qdisc.

`fw_change()` parses options, creates the head if needed, validates that all filters use the same mask, initializes extensions, binds classid if supplied, and links the filter into the bucket. Replacement allocates a fresh filter, validates new parameters, swaps it under RCU, unbinds the old class, and queues old extension cleanup.

Deletion unlinks the requested filter, unbinds class state, queues deferred destruction, and reports whether all buckets are empty. Destruction walks all buckets and frees every filter before freeing the head with RCU.

## Dependencies
The classifier depends on `skb->mark`, netlink parsing, `tcf_exts_validate()` and `tcf_exts_exec()`, `tcf_change_indev()`/`tcf_match_indev()`, class binding helpers, RCU pointer access, and TC block/qdisc helpers for legacy behavior.

## Integration Points
The user-visible integration is the `fw` classifier in `tc filter`. It consumes marks typically set by netfilter or other packet-processing stages. It integrates with TC actions through `TCA_FW_ACT`/`TCA_FW_POLICE`, with classful qdiscs through `TCA_FW_CLASSID`, and with shared-block restrictions by disabling legacy implicit classification on shared blocks.

## Risks
All explicit filters under one head must share a single mask; mismatched mask updates return `-EINVAL`. The legacy path only works when no explicit options have created the head. Replacement uses RCU swap and deferred extension cleanup, so missing net references or unbinds would cause use-after-free or leaks. Bucket scans are linear within hash collisions.

## Test/Build Signals
Build signal is successful registration of `cls_fw_ops` under the `"fw"` alias. Runtime tests should cover legacy mark classid behavior, explicit `handle` matching, non-default masks, `indev` filtering, action execution, replacement, deletion of the last filter, and shared-block rejection when no explicit mark is supplied.
