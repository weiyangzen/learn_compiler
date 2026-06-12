# Research: sources/linux/include/linux/mempolicy.h

## Purpose
Declares NUMA memory policy objects and APIs for task, VMA, shared, hugepage, migration, and misplaced-page decisions. It exposes policy reference handling and parsing/string conversion for NUMA-aware allocation.

## Important APIs/Data Structures
- `struct mempolicy` stores policy mode, flags, reference count, preferred node(s), nodemask, and optional home-node/weighted interleave state when NUMA is enabled.
- `struct shared_policy` and `struct sp_node` manage shared mappings with policy ranges.
- Reference helpers include `mpol_get()`, `mpol_put()`, `mpol_cond_put()`, `mpol_dup()`, and `mpol_equal()`.
- Policy lookup and application APIs include task/VMA/shared lookups, rebind, hugepage node selection, migration, misplaced-folio handling, slab node choice, parse/to-string helpers, and OOM-domain checks.
- Non-NUMA builds provide empty structs and default stubs.

## Control Flow
Tasks and VMAs carry memory policies that guide page allocation and NUMA placement. Fault and allocation paths query effective policy, migration paths rebind or move pages when masks change, and shared mappings use range lookup. Reference helpers manage policy lifetime around those lookups.

## Dependencies
Depends on NUMA nodemasks, atomic refs, spinlocks, RB trees, VMAs, tasks, folios, VM faults, zones, and syscall/user policy definitions.

## Integration Points
Integrates `mbind`, `set_mempolicy`, VMA management, hugetlb allocation, automatic NUMA balancing, page migration, cpuset/nodemask changes, OOM domain checks, and slab allocation locality.

## Risks
Policy lifetime is refcounted and conditional; missing gets/puts can leak or use freed policy. Rebinding nodemasks must preserve semantics across hotplug/cpuset changes. Non-NUMA stubs return defaults, so tests must include NUMA builds for real behavior.

## Test/Build Signals
Build signals include NUMA and non-NUMA configurations. Runtime validation should cover policy syscalls, VMA duplication, shared policy ranges, hugepage node choice, page migration/misplacement, parse/string round trips, and node hotplug rebinds.
