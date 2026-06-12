# Research: sources/linux/kernel/scs.c

## Purpose

This file manages Shadow Call Stack allocation, release, accounting, and per-CPU caching for tasks. Shadow Call Stack memory stores protected return-address state on architectures/configurations that enable SCS, with optional dynamic enablement.

## Important APIs and Data Structures

- `dynamic_scs_enabled` is a static key when `CONFIG_DYNAMIC_SCS` is enabled.
- `NR_CACHED_SCS` defines two cached SCS allocations per CPU, matching the small VMAP stack cache model.
- `scs_cache` is a per-CPU array of cached shadow stack pointers.
- `__scs_account()` charges or uncharges `NR_KERNEL_SCS_KB` against the allocation's NUMA node.
- Allocation/release APIs include `scs_alloc()`, `scs_free()`, `scs_prepare()`, `scs_release()`, and boot setup `scs_init()`.
- Internal helpers include `__scs_alloc()`, `scs_cleanup()`, and `scs_check_usage()`.

## Control Flow

`scs_init()` exits early when SCS is disabled. Otherwise it registers a CPU hotplug cleanup state so cached per-CPU shadow stacks are freed when CPUs are torn down.

`scs_prepare()` is called for a task before it runs with SCS. It checks `scs_is_enabled()`, allocates an SCS object for the requested node, and stores the base pointer into both `task_scs(tsk)` and `task_scs_sp(tsk)`.

`scs_alloc()` calls `__scs_alloc()`, which first tries to pop an allocation from the current CPU's cache with `this_cpu_xchg()`. Cached memory is unpoisoned, cleared, and returned. On cache miss it uses `__vmalloc_node_range()` with `GFP_SCS`. The public allocator writes `SCS_END_MAGIC`, poisons the allocation for KASAN, accounts it, and returns it with reset KASAN tag.

`scs_release()` checks whether SCS is enabled and present, warns if the end magic is corrupted, optionally reports high-water usage under `CONFIG_DEBUG_STACK_USAGE`, and calls `scs_free()`. `scs_free()` unaccounts first, tries to store the pointer in the per-CPU cache with `this_cpu_cmpxchg()`, and falls back to KASAN unpoisoning plus `vfree_atomic()` when the cache is full.

## Dependencies

The file depends on CPU hotplug, KASAN vmalloc poisoning APIs, vmalloc/vfree, page and node accounting, per-CPU operations, task SCS accessors from `<linux/scs.h>`, and task metadata for debug usage reports. It uses `vfree_atomic()` because release can occur in interrupt context.

## Integration Points

Task creation integrates through `scs_prepare()`, and task teardown integrates through `scs_release()`. Memory accounting integrates with vmstat via `NR_KERNEL_SCS_KB`. CPU hotplug integrates through `cpuhp_setup_state()` and `scs_cleanup()`. KASAN integration intentionally poisons live SCS memory to catch accidental normal accesses while allowing reuse/free paths to unpoison it.

## Risks

The allocator can be called in contexts that constrain sleeping, so freeing uses atomic-safe paths. Incorrect KASAN poison/unpoison sequencing can either hide real misuse or trigger false positives. Per-CPU cache operations must tolerate interrupt context and CPU hotplug cleanup. Corrupted `SCS_END_MAGIC` indicates memory corruption or stack overflow and is warned during release. Accounting assumes `vmalloc_to_page()` succeeds for SCS allocations.

## Test and Build Signals

Build signals include configurations with and without `CONFIG_DYNAMIC_SCS`, KASAN, debug stack usage, and SCS architecture support. Runtime signals include task fork/exit under SCS, CPU hotplug cycles that exercise `scs_cleanup()`, KASAN reports for accidental SCS access, vmstat changes in `NR_KERNEL_SCS_KB`, and warnings from `task_scs_end_corrupted()`.
