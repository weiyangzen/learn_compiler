# Research: sources/linux/mm/swap.c

## Purpose

`swap.c` contains generic VM folio lifecycle and LRU batching logic, despite the historical filename. It manages folio release, per-CPU LRU add/move/deactivate/lazyfree queues, LRU cost accounting, LRU drain synchronization, batched folio reference drops, memcg LRU reparenting, and the `vm.page-cluster` sysctl default.

## Important APIs/Data Structures

- Global tuning: `page_cluster` and `swap_setup()` register `/proc/sys/vm/page-cluster`.
- Per-CPU batching: `struct cpu_fbatches` contains `folio_batch` queues for `lru_add`, `lru_deactivate_file`, `lru_deactivate`, `lru_lazyfree`, optional `lru_activate`, and IRQ-protected `lru_move_tail`.
- Folio release APIs: `__folio_put()`, `folios_put_refs()`, `release_pages()`, and `__folio_batch_release()`.
- LRU operations: `folio_add_lru()`, `folio_add_lru_vma()`, `folio_mark_accessed()`, `folio_activate()`, `folio_rotate_reclaimable()`, `deactivate_file_folio()`, `folio_deactivate()`, and `folio_mark_lazyfree()`.
- Drain controls: `lru_add_drain_cpu()`, `lru_add_drain()`, `lru_add_drain_cpu_zone()`, `lru_add_drain_all()`, `lru_cache_disable()`, and global `lru_disable_count`.
- Accounting and helpers: `lru_note_cost_unlock_irq()`, `lru_note_cost_refault()`, `folio_batch_remove_exceptionals()`, and memcg `lru_reparent_memcg()`.

## Control Flow

Folio release begins in `__folio_put()`: zone-device and hugetlb folios use special release paths; ordinary folios are removed from LRU if needed, unqueued from deferred split, uncharged from memcg, and returned to the page allocator. Batched release via `folios_put_refs()` subtracts references, groups folios that reach zero, removes them from LRU under reused `lruvec` locks, uncharges them in batch, and frees them in batch.

LRU insertion and movement are deferred through per-CPU batches. `folio_add_lru()` queues a folio into `lru_add`; `folio_batch_move_lru()` later locks the right `lruvec`, runs the selected movement callback, sets the LRU bit, unlocks, and drops the batch reference. Movement callbacks implement the actual state transitions: `lru_add()` chooses evictable versus unevictable placement, `lru_activate()` moves inactive referenced folios active, `lru_deactivate_file()` pushes reclaim candidates inactive or tail-rotated, `lru_deactivate()` clears active/referenced state, and `lru_lazyfree()` converts clean anonymous swapbacked folios into lazyfree file-LRU-like folios.

`folio_mark_accessed()` implements the classic referenced-to-active promotion sequence unless multi-generational LRU is enabled, in which case it updates generational reference bits. If the folio is still only in the local add batch, `__lru_cache_activate_folio()` can mark it active before it reaches the real LRU.

Drain paths flush per-CPU batches locally or across CPUs. On SMP, `__lru_add_drain_all()` uses a generation counter, memory barriers, a mutex, CPU masks, and `mm_percpu_wq` work items so racing global drains do not miss folios added on another CPU. `lru_cache_disable()` increments `lru_disable_count`, waits for readers with expedited RCU synchronization, then drains all LRU and buffer-head caches before migration/isolation code proceeds.

## Dependencies

The file depends on folio/page-cache primitives, memcg accounting, LRU vector locking, workingset activation/refault accounting, multi-gen LRU helpers, mlock drains, buffer-head LRU invalidation, CPU hotplug/workqueue infrastructure, hugetlb and zone-device release hooks, and pagemap tracepoints. `CONFIG_SMP`, `CONFIG_LRU_GEN`, and `CONFIG_MEMCG` significantly change code paths.

## Integration Points

Page-cache, reclaim, swap, migration, mlock, and filesystem invalidation code call these folio APIs to place, activate, deactivate, lazyfree, rotate, drain, and release folios. `truncate.c` uses `deactivate_file_folio()` when invalidation cannot remove a folio. Swap readahead calls `lru_add_drain()` after creating swap-cache folios. Memcg offlining calls `lru_reparent_memcg()` to move LRU state to the parent cgroup.

## Risks

- Per-CPU LRU batches intentionally delay real LRU visibility; callers that need global ordering must drain first.
- Locking differs between normal and IRQ-protected batches; using the wrong batch/lock pairing can race with interrupt-context tail rotation.
- `lru_add_drain_all()` relies on carefully paired barriers and generation checks; weakening them can miss remote CPU additions.
- LRU bit transitions must be balanced around `folio_test_clear_lru()` and `folio_set_lru()` or folios can disappear from reclaim accounting.
- Multi-gen LRU reference handling bypasses several classic active/referenced transitions, so mixed assumptions can skew reclaim.
- `lru_cache_disable()` must be paired with enable logic elsewhere; leaked disables would force synchronous LRU operations.

## Test/Build Signals

Build coverage should include SMP and !SMP, `CONFIG_LRU_GEN`, `CONFIG_MEMCG`, hugetlb, and zone-device memory. Runtime signals include stable LRU page counters, no `VM_BUG_ON_FOLIO` for double-LRU insertion, successful repeated `lru_add_drain_all()` under CPU hotplug/workqueue load, correct `/proc/sys/vm/page-cluster` registration and bounds, no memcg LRU size drift after reparenting, and reclaim behavior that rotates/deactivates/lazyfrees folios without reference leaks.
