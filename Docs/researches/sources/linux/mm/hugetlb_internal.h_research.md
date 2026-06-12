# Research: sources/linux/mm/hugetlb_internal.h

## Purpose
`hugetlb_internal.h` defines internal helpers shared by the HugeTLB implementation files. It centralizes gigantic-page runtime checks, round-robin NUMA node selection for pool allocation/freeing, selected core folio pool operations, demotion, sysfs store plumbing, and init hooks for sysfs/sysctl.

## Important APIs/data structures
- `hstate_is_gigantic_no_runtime()` identifies hstates that represent gigantic pages when runtime gigantic page support is unavailable.
- `next_node_allowed()` and `get_valid_node_allowed()` normalize node ids against an allowed nodemask.
- `hstate_next_node_to_alloc()` advances an external next-node cursor for allocations.
- `hstate_next_node_to_free()` advances `h->next_nid_to_free` for balanced freeing.
- `for_each_node_mask_to_alloc()` and `for_each_node_mask_to_free()` wrap the node-balancing loops used by pool growth/shrink and demotion paths.
- External declarations expose `remove_hugetlb_folio()`, `add_hugetlb_folio()`, `init_new_hugetlb_folio()`, `prep_and_add_allocated_folios()`, `demote_pool_huge_page()`, and `__nr_hugepages_store_common()`.
- Init declarations expose `hugetlb_sysfs_init()` and `hugetlb_sysctl_init()`, with a no-op sysctl stub when sysctl support is disabled.

## Control flow
Allocation and free loops pass an allowed nodemask into the macros. Each iteration selects a valid current node, advances the next-node pointer with wraparound, and lets the caller try allocation or free work on that node. Sysfs and sysctl writers route pool-size changes through `__nr_hugepages_store_common()` instead of duplicating resizing policy.

## Dependencies
The header depends on public HugeTLB definitions, hugetlb cgroup definitions, nodemask helpers, hstate fields, `MAX_NUMNODES`, and `CONFIG_SYSCTL`.

## Integration points
`hugetlb.c` implements the exported internal functions and uses the node helpers. `hugetlb_sysfs.c` and `hugetlb_sysctl.c` include this header to call common resizing and demotion code. `hugetlb_cma.c` indirectly shares hstate predicates with the core through the HugeTLB helper set.

## Risks
The node-selection helpers assume non-empty allowed masks and assert with `VM_BUG_ON` if the selected node exceeds `MAX_NUMNODES`. The allocation macro mutates an external cursor, while the free macro mutates the hstate cursor, so callers must pass the intended state. Gigantic no-runtime checks are used to reject sysfs/sysctl operations; missing the check in new writers could expose unsupported runtime behavior.

## Test/build signals
Build signals include sysctl-enabled and sysctl-disabled builds. Runtime signals are balanced distribution of pool allocation/free across allowed NUMA nodes, successful sysfs/sysctl resizing through the common helper, and correct rejection of unsupported gigantic-page runtime operations.
