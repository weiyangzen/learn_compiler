# Research: sources/linux/mm/mempolicy.c

## Purpose

`mempolicy.c` implements NUMA memory policy for tasks, VMAs, shared mappings, page allocation, page migration, NUMA balancing, tmpfs policy parsing, and weighted interleaving. It provides the kernel backing for `mbind(2)`, `set_mempolicy(2)`, `get_mempolicy(2)`, `migrate_pages(2)`, and `set_mempolicy_home_node(2)`, and it routes allocation requests to nodes according to policies such as local, preferred, preferred-many, bind, interleave, and weighted interleave.

## Important APIs/Data Structures

- Primary policy object is `struct mempolicy`, allocated from `policy_cache`, reference-counted with `mpol_get()/mpol_put()` wrappers and freed via `__mpol_put()` using RCU.
- Shared file policy state uses `struct shared_policy`, `struct sp_node`, `sn_cache`, and an rb-tree keyed by file page offsets.
- Weighted interleave state is `struct weighted_interleave_state`, the RCU pointer `wi_state`, `node_bw_table`, and `wi_state_lock`.
- Syscall entry points are `SYSCALL_DEFINE6(mbind)`, `SYSCALL_DEFINE3(set_mempolicy)`, `SYSCALL_DEFINE5(get_mempolicy)`, `SYSCALL_DEFINE4(migrate_pages)`, and `SYSCALL_DEFINE4(set_mempolicy_home_node)`.
- Allocation entry points include `vma_alloc_folio_noprof()`, `alloc_pages_noprof()`, `alloc_frozen_pages_noprof()`, `folio_alloc_noprof()`, `folio_alloc_mpol_noprof()`, `alloc_pages_bulk_mempolicy_noprof()`, `huge_node()`, and `mempolicy_slab_node()`.
- Migration and placement helpers include `queue_pages_range()`, `do_migrate_pages()`, `mpol_misplaced()`, `policy_nodemask()`, `interleave_nid()`, `weighted_interleave_nid()`, `vma_migratable()`, and `apply_policy_zone()`.
- Initialization and formatting helpers include `numa_policy_init()`, `numa_default_policy()`, `mpol_parse_str()`, and `mpol_to_str()`.

## Control Flow

Policy creation starts in `mpol_new()`, which validates mode/nodemask combinations, handles `MPOL_DEFAULT` as a `NULL` policy, maps empty `MPOL_PREFERRED` to `MPOL_LOCAL` when allowed, and initializes a new policy object. `mpol_set_nodemask()` then intersects or remaps user nodes through cpuset and `N_MEMORY`, stores either the user mask or cpuset mask for later rebinding, and calls the mode-specific constructor in `mpol_ops`.

`set_mempolicy()` enters through `kernel_set_mempolicy()`, sanitizes flags, copies the user nodemask with `get_nodes()`, and calls `do_set_mempolicy()`. That function builds the new policy, installs it under `task_lock(current)`, resets interleave cursor state for interleave modes, and drops the old policy.

`mbind()` enters through `kernel_mbind()` and `do_mbind()`. It validates the address range and flags, creates a policy, optionally disables the LRU cache for migration, locks the mmap for write, sets the nodemask, walks page tables with `queue_pages_range()` to find pages not matching the target mask, modifies/splits VMAs through `mbind_range()` and `vma_replace_policy()`, then migrates queued folios with `migrate_pages()` using `alloc_migration_target_by_mpol()`.

`get_mempolicy()` enters through `kernel_get_mempolicy()` and `do_get_mempolicy()`. It can return allowed cpuset mems, a VMA/shared policy at an address, the task policy, the next interleave node, or the actual page node under `MPOL_F_NODE | MPOL_F_ADDR`; nodemasks are copied back with `copy_nodes_to_user()`.

`migrate_pages()` uses `kernel_migrate_pages()` to copy source/destination masks, find and permission-check the target task, verify cpuset/security access, get the `mm_struct`, and call `do_migrate_pages()`. `do_migrate_pages()` chooses source/destination node pairs using `node_remap()` and calls `migrate_to_node()` for each pair; `migrate_to_node()` queues pages from the whole address space and calls the core migration engine.

Allocation flow starts by resolving the effective policy with `get_task_policy()` or `get_vma_policy()`. `policy_nodemask()` converts that policy into a preferred nid and optional nodemask. `alloc_pages_mpol()` handles preferred-many two-pass fallback, THP locality heuristics, bind/preferred nodemasks, and interleave accounting. Bulk allocation has dedicated paths for normal interleave, weighted interleave, preferred-many, and generic nodemask allocation.

Shared policy flow uses `mpol_shared_policy_lookup()` for lookup, `mpol_set_shared_policy()` plus `shared_policy_replace()` for range replacement/splitting, `mpol_shared_policy_init()` to contextualize tmpfs mount policies, and `mpol_free_shared_policy()` to release the rb-tree.

Weighted interleave can be driven automatically through `mempolicy_set_node_perf()` and bandwidth-to-weight reduction, or manually via sysfs. `mempolicy_sysfs_init()` creates `/sys/kernel/mm/mempolicy/weighted_interleave`, adds node files for memory nodes, and registers a hotplug notifier so new memory nodes gain/remove weight attributes.

## Dependencies

- NUMA, cpuset, node distance, and node-state infrastructure: `node_states`, `node_online()`, `node_distance()`, `cpuset_current_mems_allowed`, `cpuset_mems_allowed()`, and `read_mems_allowed_begin()/retry()`.
- VM internals: VMA iteration/modification, page-table walking, folios, hugetlb, transparent huge pages, page migration, KSM, rmap, MMU notifiers, and memory tiers.
- Syscall/user-copy infrastructure: `copy_from_user()`, compat bitmaps, `put_user()`, tagged address stripping, `ptrace_may_access()`, `security_task_movememory()`, and capability checks.
- Optional configuration gates include `CONFIG_NUMA`, `CONFIG_NUMA_MIGRATION`, `CONFIG_NUMA_BALANCING`, `CONFIG_HUGETLBFS`, `CONFIG_TMPFS`, and `CONFIG_SYSFS`.
- `Kconfig` builds this file only under `CONFIG_NUMA`; `kernel/sys_ni.c` supplies no-op syscall stubs when unavailable.

## Integration Points

- Core page allocator wrappers call into policy-aware allocation, so task and VMA policies affect anonymous/file-backed page placement, THP allocation, folio allocation, slab-node selection, hugetlb selection, and vmalloc bulk allocations.
- Fault-time NUMA balancing uses `folio_can_map_prot_numa()`, `change_prot_numa()`, and `mpol_misplaced()` to decide whether to make mappings hint-faultable and whether to migrate misplaced folios.
- Cpuset code rebinds task and VMA policies via `mpol_rebind_task()` and `mpol_rebind_mm()` when allowed memory nodes change.
- tmpfs and other shared mappings use `mpol_shared_policy_*` and optional `vm_ops->get_policy/set_policy` hooks.
- KVM is explicitly allowed to use exported module symbols such as `get_task_policy`, `__mpol_put`, and shared policy helpers through `EXPORT_SYMBOL_FOR_MODULES(..., "kvm")`.
- Documentation and ABI integration is reflected by the sysfs weighted-interleave tree and the user-facing NUMA policy syscalls.

## Risks

- Policy state is accessed under a mix of task locks, mmap locks, RCU, cpuset sequence checks, and rb-tree locks; missing the intended lock/refcount rule can produce use-after-free or policy drift.
- Migration paths intentionally tolerate races with page-table changes, shared folios, hugetlb state, and LRU isolation; strict mode reports some placement failures as `-EIO`.
- `MPOL_F_STATIC_NODES`, `MPOL_F_RELATIVE_NODES`, cpuset rebinding, and user nodemask preservation have subtle semantics that can surprise callers during cpuset changes.
- Weighted interleave state is RCU-published and hotplug-sensitive; manual sysfs mode and automatic bandwidth mode intentionally interact but require careful replacement/freeing.
- Local source anomalies visible in this subset are build risks: `mpol_to_str()` contains an apparent extra closing brace after flag formatting, and the file should be compile-checked before deeper behavioral tests.

## Test/Build Signals

- Build signal: `sources/linux/mm/Makefile` compiles `mempolicy.o` under `CONFIG_NUMA`.
- Syscall coverage should exercise valid and invalid modes, flag sanitization, cpuset-filtered masks, address-based `get_mempolicy()`, `MPOL_F_NODE`, `MPOL_F_MEMS_ALLOWED`, `set_mempolicy_home_node()`, and permission failures for `MPOL_MF_MOVE_ALL` and cross-process migration.
- Allocation coverage should include bind, preferred, preferred-many, local, interleave, weighted interleave, THP, hugetlb, bulk allocation, and VMA-specific policy.
- Runtime signals include `/sys/kernel/mm/mempolicy/weighted_interleave/auto`, per-node weight files, `numa_balancing=`, and NUMA balancing sysctl state.
- Existing selftests and subsystem tests in the broader tree reference `mbind`, `get_mempolicy`, `set_mempolicy`, `migrate_pages`, and KVM guest memory policy behavior, but this report is based on the listed source file and directly visible build hooks.
