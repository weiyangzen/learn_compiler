# Research: sources/linux/net/ceph/crush/mapper.c

## Purpose
Implements the core CRUSH placement algorithm: finding rules, choosing bucket items, honoring weights/out devices, and executing CRUSH rule steps to produce OSD placement vectors.

## Important APIs and Data Structures
Public functions are `crush_find_rule()`, `crush_init_workspace()`, and `crush_do_rule()`. Internal algorithms cover uniform, list, tree, straw, and straw2 buckets. Workspace state is `struct crush_work` with per-bucket `struct crush_work_bucket` permutation caches. Rule execution uses `struct crush_rule_step`, output arrays, weight vectors, and optional `struct crush_choose_arg`.

## Control Flow
`crush_find_rule()` scans rule masks. Bucket choose helpers select one item based on hash input, replica position, algorithm, and optional choose args. `crush_choose_firstn()` performs depth-first selection with collision/out rejection, retries, chooseleaf recursion, stable/vary-r behavior, and local fallback. `crush_choose_indep()` provides positionally stable independent selection. `crush_do_rule()` interprets TAKE, SET_* tunables, CHOOSE/CHOOSELEAF, and EMIT steps, swapping work arrays until final results are emitted.

## Dependencies
Depends on CRUSH data structures, CRUSH hash functions, fixed-point log tables, string/memory helpers, division helpers, and map tunables populated by OSD map decode.

## Integration Points
Called by Ceph OSD map/client code to map objects to acting sets. Workspace must be initialized with `crush_init_workspace()` for the current map before calling `crush_do_rule()`.

## Risks
This is compatibility-critical placement code. Changes to retry accounting, `r` variation, straw2 log math, out checks, collision handling, or workspace sizing can remap data. Workspace reuse must be thread-local or otherwise isolated.

## Test/Build Signals
Builds as `crush/mapper.o`. Validate against known CRUSH map test vectors for all bucket algorithms, firstn and indep modes, chooseleaf recursion, device out weights, choose args, stable/vary-r tunables, and malformed rule/bucket bounds.
