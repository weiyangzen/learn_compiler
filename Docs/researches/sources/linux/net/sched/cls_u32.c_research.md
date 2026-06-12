# Research: sources/linux/net/sched/cls_u32.c

## Purpose
`cls_u32.c` implements the TC `"u32"` classifier, a generic 32-bit key/mask packet classifier. It organizes filters as key nodes in hash tables, supports linked hash tables for multi-stage matching, optional mark/performance counters, class binding, actions, and hardware offload.

## Important APIs and Data Structures
- `cls_u32_ops` registers classifier kind `"u32"`.
- `struct tc_u_knode` represents a key node with handle, upstream/downstream hash tables, selector keys, extensions, class result, indev, flags, offload count, and optional counters.
- `struct tc_u_hnode` is a hash table with handle, priority, divisor, refcount, per-table IDR, root marker, flags, and flexible bucket array.
- `struct tc_u_common` is shared per block/qdisc key and stores hnode list, handle IDR, refcount, and knode count.
- `struct tc_u32_sel` and `struct tc_u32_key` define user-provided matching offsets, masks, values, and offset-eating/hash behavior.

## Control Flow
`u32_init()` creates a root hnode and either creates or references a shared `tc_u_common`, keyed by shared block or qdisc. `u32_classify()` starts at the root table, walks key chains, validates packet offsets, applies key/mask comparisons, optional mark matching, and descends into linked tables. A small stack tracks table descent so terminal checks can resume after subtable traversal. Terminal nodes copy `res`, check input device, update optional counters, and execute extensions.

`u32_change()` has three major paths: replace an existing knode, create a new hnode when `TCA_U32_DIVISOR` is present, or create a new knode. It parses flags, chooses the target table and bucket, generates or validates handles, copies selectors, initializes optional counters and extensions, binds classid, offloads hnodes/knodes when requested, and inserts nodes in sorted handle order.

Deletion removes knodes or non-root hnodes. Destruction clears all nodes, removes offloaded state, manages hnode references, destroys IDRs, and releases shared `tc_u_common` when its refcount drops to zero.

## Dependencies
The file depends on TC core, netlink parsing, flexible allocation helpers, IDR, RCU, optional `CONFIG_CLS_U32_PERF` and `CONFIG_CLS_U32_MARK`, unaligned skb header access helpers, class binding, and `TC_SETUP_CLSU32` hardware offload APIs.

## Integration Points
User space configures selectors, hash tables, classids, links, indev, mark matches, and flags through `TCA_U32_*` attributes. The classifier integrates with TC actions via `TCA_U32_ACT`/`TCA_U32_POLICE`, shared TC blocks through `tc_u_common_ptr()`, hardware drivers through `TC_SETUP_CLSU32`, and classful qdiscs through `tcf_result`.

## Risks
Handle derivation is complex: table id, bucket id, and node id occupy different bits and must match the selected hnode. Linked hnodes use refcounts and must not allow root linking or deletion while referenced. Selector offsets can fail on short packets, and recursive hash-table traversal can hit the configured stack depth. Replacement shares per-CPU stats with old nodes temporarily, making the two destruction paths important. `skip_sw` requires successful offload.

## Test/Build Signals
Build signals include module init messages and registration of `"u32"`. Runtime tests should cover table creation with valid/invalid divisors, generated and explicit handles, selector matching at offsets, linked table traversal, terminal action execution, indev checks, optional mark/perf stats, offload add/delete/reoffload, root deletion rejection, and `tc filter show` dumps for hnodes and knodes.
