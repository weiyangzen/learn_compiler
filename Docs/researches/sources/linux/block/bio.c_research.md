# Research: sources/linux/block/bio.c

## Purpose
This file is the core implementation of the block layer's `struct bio` lifecycle and helper operations. It manages bio allocation and freeing, bioset infrastructure, cloning and chaining, data-buffer attachment and copying, bounce-buffer helpers, synchronous wait wrappers, completion handling, page-dirty support for direct I/O, and trimming/splitting of bios as they move through the block stack.

## Important APIs/Data Structures
- `struct bio_alloc_cache`, `struct bio_slab`, and the global `fs_bio_set` implement the main allocation strategy for bios, including per-CPU caches, slab pools, and rescuer workqueues.
- `bio_init()`, `bio_uninit()`, `bio_reset()`, `bio_reuse()`, `bio_alloc_bioset()`, `bio_put()`, and `bioset_init()` / `bioset_exit()` define the creation and teardown lifecycle.
- Cloning and chaining are handled by `bio_chain()`, `bio_chain_and_submit()`, `bio_alloc_clone()`, `bio_init_clone()`, and the completion helper `__bio_chain_endio()`.
- Data-manipulation helpers include `bio_add_*` families, `bio_iov_iter_bounce()` / `bio_iov_iter_unbounce()`, `bio_copy_data()`, `bio_split()`, `bio_trim()`, `guard_bio_eod()`, and `__bio_advance()`.
- Completion and synchronous wrappers include `bio_endio()`, `bio_await()`, `submit_bio_wait()`, and `bio_submit_or_kill()`.

## Control Flow
Allocation begins with `bio_alloc_bioset()`, which tries the per-CPU cache or slab allocator first, falls back to mempools under reclaim-allowed contexts, and punts already-queued bios to a rescuer workqueue before blocking to avoid deadlock under `submit_bio_noacct()` recursion. `bio_init()` or `bio_init_inline()` then reset the visible state, optionally associating the bio with a blk-cgroup. Once populated, bios can be chained, cloned, split, or trimmed; the clone path preserves crypto, integrity, and cgroup associations through `__bio_clone()`, while `bio_split()` and `bio_trim()` advance both normal and integrity iterators. For direct-I/O style buffering, `bio_iov_iter_bounce()` allocates folios and either copies write data in or prepares a read bounce layout, with `bio_iov_iter_unbounce()` reversing that on completion. Completion itself funnels through `bio_endio()`: it waits for chained sub-bios, consults integrity completion logic, ends zone and rq_qos accounting, emits trace completion, unwinds chained bios iteratively to avoid recursion, releases blk-cgroup references as a safety net, and finally invokes the caller's `bi_end_io`.

## Dependencies
The file depends on core MM, page-pinning, workqueue, mempool, block-device, blk-crypto, blk-integrity, blk-cgroup, rq-qos, and tracing infrastructure. It integrates with queue limits, zone support, disk lockdep maps, CPU hotplug callbacks, and optional blk-cgroup accounting guarded by `CONFIG_BLK_CGROUP`.

## Integration Points
Nearly every block-layer user depends on this file, because `struct bio` is the common I/O carrier across filesystems, direct I/O, MD/DM stacking, and device drivers. It ties into `bio-integrity.c` through `bio_uninit()`, `__bio_advance()`, `bio_split()`, and `bio_endio()`, and into blk-cgroup through automatic association on init/reset and release on uninit/endio.

## Risks
The allocation paths are intentionally intricate because they must preserve forward progress under memory pressure and recursive stacking; misuse of bioset mempools can still deadlock if callers allocate more than allowed before submitting. Completion is similarly subtle because chained bios, integrity endio deferral, and caller-owned `bi_end_io` all share the same control point. The direct-I/O dirty-page and bounce-buffer helpers also cross interrupt, workqueue, and page-pin boundaries, so lifetime bugs there can surface as leaks or stale dirty accounting rather than immediate crashes.

## Test/Build Signals
Build signals include the `subsys_initcall(init_bio)` initialization of global biovec slabs and `fs_bio_set`, plus successful compilation of optional blk-cgroup and integrity branches. Runtime signals are healthy bioset initialization, working rescuer behavior under allocation pressure, correct synchronous completion from `submit_bio_wait()`, and stable split/trim/completion behavior when integrity or cgroup metadata are attached.
