# Research: sources/linux/mm/memcontrol-v1.h

## Purpose

`memcontrol-v1.h` is the narrow header boundary for memory-controller code shared with or specific to legacy cgroup v1 support. It exposes common memcg iteration/stat declarations, declares v1-only hooks used by the broader memory-controller implementation, defines the resource-type encoding enum for legacy cgroup files, and provides no-op inline fallbacks when `CONFIG_MEMCG_V1` is disabled.

## Important APIs/Data Structures

- `for_each_mem_cgroup_tree(iter, root)` and `for_each_mem_cgroup(iter)`: iteration macros around `mem_cgroup_iter()`. The header documents that premature loop exits require `mem_cgroup_iter_break()` for reference handling.
- Common declarations: `drain_all_stock()`, `memcg_events()`, `memory_stat_show()`, and `mem_cgroup_private_id_get_online()`.
- `do_memsw_account()`: v1 inline predicate that is true when the memory controller is not on the default hierarchy; the disabled fallback always returns false.
- V1 event/stat declarations: `memcg_events_local()`, `memcg_page_state_local()`, `memcg_page_state_local_output()`, `memcg1_alloc_events()`, and `memcg1_free_events()`.
- Lifecycle declarations: `memcg1_memcg_init()`, `memcg1_remove_from_trees()`, `memcg1_soft_limit_reset()`, and `memcg1_css_offline()`.
- `enum res_type`: legacy file resource classes `_MEM`, `_MEMSWAP`, `_KMEM`, and `_TCP`, consumed by cgroup file private encoding in `memcontrol-v1.c`.
- OOM and accounting hooks: `memcg1_oom_prepare()`, `memcg1_oom_finish()`, `memcg1_oom_recover()`, `memcg1_commit_charge()`, `memcg1_uncharge_batch()`, `memcg1_stat_format()`, reparenting helpers, `memcg1_account_kmem()`, `memcg1_tcpmem_active()`, `memcg1_charge_skmem()`, and `memcg1_uncharge_skmem()`.
- External file-table declarations: `memsw_files[]` and `mem_cgroup_legacy_files[]`.

## Control Flow

When v1 support is compiled in, the broader memcg implementation includes this header and calls the declared hooks at lifecycle and accounting points. New memcgs are initialized through `memcg1_memcg_init()`, get event storage from `memcg1_alloc_events()`, and are detached from soft-limit trees and event lists through `memcg1_remove_from_trees()`/`memcg1_css_offline()`. Charge and uncharge paths call `memcg1_commit_charge()` and `memcg1_uncharge_batch()` to update v1 events, thresholds, and soft-limit state. OOM paths call the prepare/finish/recover hooks to support legacy userspace OOM handling. Stat and reparenting paths use the v1 format and local-state helpers to preserve the legacy file ABI.

When `CONFIG_MEMCG_V1` is not set, this header keeps callers simple by replacing most hooks with inline no-ops or success returns. In that mode, memsw accounting is disabled, event allocation succeeds trivially, OOM preparation returns true, TCP memory accounting is inactive, and socket-memory charging succeeds without touching counters.

## Dependencies

The header includes `<linux/cgroup-defs.h>` and otherwise relies on declarations from surrounding memory-controller headers for `struct mem_cgroup`, `struct folio`, `struct seq_file`, `struct seq_buf`, `struct cgroup_subsys_state`, `struct cftype`, `gfp_t`, `memory_cgrp_subsys`, and page-counter helpers. The inline implementations access fields such as `memcg->soft_limit`, `memcg->tcpmem`, and `memcg->tcpmem_active`, so including code must see complete memcg definitions before using those inlines.

## Integration Points

- `memcontrol-v1.c` provides the compiled implementations for the declarations under `CONFIG_MEMCG_V1`.
- The main memory-controller code can call v1 hooks without scattering `#ifdef CONFIG_MEMCG_V1` around every call site.
- The iteration macros integrate with the common `mem_cgroup_iter()` reference model.
- `do_memsw_account()` centralizes the distinction between legacy memory+swap accounting and cgroup v2's default hierarchy.
- The exported cftype arrays connect v1 file definitions to cgroup registration outside this header.

## Risks

- The iteration macros hide reference-management obligations; breaking out without `mem_cgroup_iter_break()` can leak references or leave iterator state inconsistent.
- No-op fallbacks must match the expectations of callers in non-v1 builds. Changing return values, especially for charge or OOM hooks, can alter behavior even when v1 is disabled.
- The header exposes inline access to memcg internals, so field renames or layout changes in the main memcg structure require coordinated updates.
- `do_memsw_account()` depends on hierarchy mode, not just config state; callers must not treat it as a static compile-time feature.
- The resource enum must stay synchronized with file-private encoding users in `memcontrol-v1.c`.

## Test/Build Signals

- The key build signal is successful compilation with both `CONFIG_MEMCG_V1=y` and `CONFIG_MEMCG_V1=n`, because the header intentionally changes many APIs from external declarations to inline stubs.
- Runtime signals in v1 builds are indirect: legacy memory cgroup files should register, memsw behavior should follow `do_memsw_account()`, and v1 hooks should update stats/events/OOM state.
- Runtime signals in non-v1 builds are absence-oriented: callers should compile and run without legacy files, event allocation, soft-limit tree operations, memsw accounting, or TCP memory charging side effects from these hooks.
