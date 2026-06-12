# Research: sources/linux/net/ceph/crush/crush.c

## Purpose
Provides CRUSH map utility functions for bucket weight lookup and destruction of buckets, rules, and full maps.

## Important APIs and Data Structures
Functions include `crush_bucket_alg_name()`, `crush_get_bucket_item_weight()`, bucket-specific destroy helpers, `crush_destroy_bucket()`, `crush_destroy()`, and `crush_destroy_rule()`. Data structures are the common `struct crush_bucket` header and its uniform, list, tree, straw, and straw2 variants.

## Control Flow
Weight lookup checks item index bounds, dispatches by bucket algorithm, and returns the correct per-item or node-derived weight. Destruction dispatches by algorithm to free variant-owned arrays, frees the common bucket, then frees map arrays, rules, kernel-only names and choose arguments, and finally the map itself.

## Dependencies
Depends on kernel slab allocation in-kernel or compat headers out-of-kernel, plus CRUSH structure definitions. Kernel builds also call `clear_crush_names()` and `clear_choose_args()`.

## Integration Points
Used by Ceph OSD map decode/cleanup and CRUSH placement code. `crush_get_bucket_item_weight()` supports introspection of decoded bucket contents.

## Risks
Destroy paths assume each bucket variant owns exactly the arrays freed here. Adding fields to CRUSH bucket variants requires updating these destructors. Weight lookup for tree buckets uses `crush_calc_tree_node(p)`, so tree layout assumptions must match decode.

## Test/Build Signals
Builds through `crush/crush.o`. Validate map decode followed by destroy under KASAN/kmemleak, all bucket algorithms, NULL bucket/rule slots, and item-weight lookup bounds.
