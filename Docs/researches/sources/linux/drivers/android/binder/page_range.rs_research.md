# Research: sources/linux/drivers/android/binder/page_range.rs

## Purpose
This file manages the per-process Binder mmap backing pages and integrates them with a reclaimable shrinker. It provides lazy allocation, mapping into the target VMA, tracking of "used" versus reclaimable pages, and the shrinker callbacks that can unmap and free idle pages under memory pressure.

## Important APIs/Data Structures
- `Shrinker`: wrapper around kernel `shrinker` and `list_lru` objects; registered globally by `rust_binder_main.rs`.
- `ShrinkablePageRange`: pinned owner of the Binder VMA page array, with `mm_lock`, page-state `SpinLock<Inner>`, and process `Mm`.
- `PageInfo`: per-page slot containing `list_head`, optional `Page`, and a back-pointer to the owning range.
- `register_with_vma`, `use_range`, `stop_using_range`: primary lifecycle methods used by process mapping/allocation logic.
- `copy_from_user_slice`, `read`, `write`, `fill_zero`: page-spanning data movement helpers used by allocation and transaction code.
- `rust_shrink_count`, `rust_shrink_scan`, `rust_shrink_free_page`: shrinker FFI entry points.

## Control Flow
`register_with_vma` allocates and initializes the `PageInfo` array, records the VMA base address, and stamps the VMA with Binder-specific `vm_ops` and `vm_private_data` so later operations can verify identity. Pages are not allocated yet.

When a transaction allocation needs backing memory, `use_range` walks the target page indices. Existing pages are removed from the reclaim LRU; missing pages take the slow path through `use_page_slow`, which allocates a zeroed page, safely locates the VMA under the owning mm, inserts the page into userspace with `vm_insert_page`, and then installs it into the `PageInfo`.

When a range becomes no longer actively used by any allocation, `stop_using_range` marks its pages reclaimable by pushing them onto the shrinker's LRU. Later, the shrinker calls `rust_shrink_scan`, which isolates LRU entries and invokes `rust_shrink_free_page`. That callback tries to lock the relevant mm, mmap, and page-range state without deadlocking, removes the page from `PageInfo`, unlocks the LRU spinlock, zaps the user mapping, and drops the `Page`.

Pinned drop of `ShrinkablePageRange` removes all remaining LRU entries under `mm_lock` and reconstructs the backing `KVVec<PageInfo>` for final deallocation.

## Dependencies
- Uses `kernel::mm` and `virt` abstractions heavily, including `MmWithUser`, VMA lookup, `vm_insert_page`, and `zap_vma_range`.
- Relies on the global shrinker instance created in `rust_binder_main.rs`.
- Consumed by `Process` mapping/allocation paths in `process.rs`.
- Uses the lock-order discipline documented at the top of the file to coordinate mmap lock, page spinlock, and LRU lock.

## Integration Points
- `Process::create_mapping` registers the process VMA here.
- `Process::buffer_alloc`, `buffer_raw_free`, and transaction marshalling indirectly use this module to keep allocation pages live while in use.
- The shrinker is visible kernel-wide once `Shrinker::register` runs at module init.

## Risks
- The code deliberately mixes Rust locking with raw kernel locking and FFI VMA operations; lock-order violations here would deadlock the shrinker or mmap users.
- `rust_shrink_free_page` releases the LRU lock mid-function and must avoid touching freed `ShrinkablePageRange` state afterward; that lifetime boundary is subtle.
- `use_page_slow` depends on `mmput_async` to avoid shutdown-related deadlocks when the caller is operating on a remote process mm.
- The safety contract for `read`/`write`/`copy_from_user_slice` requires callers to keep pages marked in-use for the entire operation.

## Test/Build Signals
- Build signals include module init registration of the shrinker and successful linkage of the exported `rust_shrink_*` callbacks.
- Runtime signals are successful Binder mmap setup, lazy page insertion, and reclaim under pressure without corrupting transaction buffers.
- High-value tests include concurrent allocation/free on adjacent partial pages, shrinker reclaim during binder activity, and teardown while pages remain on the LRU.
