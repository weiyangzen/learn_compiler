# Research: sources/linux/include/linux/crush/crush.h

## Purpose
This header defines Ceph CRUSH map data structures and constants. CRUSH maps describe weighted storage hierarchies, bucket algorithms, placement rules, tunables, and runtime workspaces for deterministic object placement.

## Important APIs/data structures
Important structures include `struct crush_rule_step`, `struct crush_rule_mask`, `struct crush_rule`, generic `struct crush_bucket`, weight-set and choose-arg structures, bucket variants for uniform/list/tree/straw/straw2, `struct crush_map`, `struct crush_work_bucket`, and `struct crush_work`. APIs include bucket algorithm naming, item weight lookup, destruction helpers, `crush_calc_tree_node()`, and cleanup helpers for names and choose args.

## Control flow
CRUSH users load a `struct crush_map` containing buckets, rules, type names, tunables, and optional choose args. Mapping code applies rule steps against bucket hierarchies and uses per-call workspaces to avoid repeated allocations. Destruction flows free bucket-specific allocations, rules, names, choose args, and the map.

## Dependencies
It depends on kernel integer types, red-black trees for name storage, and CRUSH mapper/hash users in adjacent CRUSH headers.

## Integration points
This file integrates the Ceph client with object placement, OSD hierarchy metadata, rule selection, and deterministic weighted replica choice.

## Risks
Map limits such as max depth, max rulesets, and weight ranges constrain valid input. Bucket-specific layouts must match their algorithm. Tunable changes can alter placement, which is data-distribution sensitive. Workspace sizing must match the map.

## Test/build signals
Ceph CRUSH mapping tests, deterministic placement vectors, malformed map validation, and bucket destruction leak checks are useful. Build coverage comes from Ceph client configurations.
