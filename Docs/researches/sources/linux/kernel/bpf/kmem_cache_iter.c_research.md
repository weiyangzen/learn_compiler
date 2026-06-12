# Research: sources/linux/kernel/bpf/kmem_cache_iter.c

## Purpose

`kmem_cache_iter.c` implements a BPF iterator target for slab `struct kmem_cache` objects and exposes open-coded iterator kfuncs for BPF programs. It allows BPF iterator programs to walk the global `slab_caches` list and receive a trusted nullable `struct kmem_cache *` context argument.

The file is intentionally tied to slab internals through `../../mm/slab.h`, and its main responsibility is safe iteration over a mutable global cache list while preserving cache lifetimes with refcount handling.

## Important APIs and Data Structures

- UAPI-sized iterator state: `struct bpf_iter_kmem_cache` stores opaque BPF-visible state.
- Kernel iterator state: `struct bpf_iter_kmem_cache_kern` stores the current `struct kmem_cache *`.
- `KMEM_CACHE_POS_START` is a sentinel used before the first list entry.
- Open-coded kfuncs:
  - `bpf_iter_kmem_cache_new()` initializes iterator state.
  - `bpf_iter_kmem_cache_next()` advances to the next cache and handles refcounts.
  - `bpf_iter_kmem_cache_destroy()` releases the current cache reference.
- Iterator context: `struct bpf_iter__kmem_cache` contains iterator metadata and current cache pointer.
- `union kmem_cache_iter_priv` lets seq_file private state be viewed as BPF-visible or kernel iterator state.
- Seq operations: `kmem_cache_iter_seq_start`, `kmem_cache_iter_seq_next`, `kmem_cache_iter_seq_stop`, and `kmem_cache_iter_seq_show`.
- Registration objects: `bpf_kmem_cache_btf_id`, `kmem_cache_iter_seq_info`, `bpf_kmem_cache_reg_info`, and `bpf_kmem_cache_iter_init()`.

## Control Flow

Open-coded iteration begins with `bpf_iter_kmem_cache_new()`, which verifies the kernel state fits in the BPF-visible opaque storage and sets `pos` to the start sentinel. `bpf_iter_kmem_cache_next()` returns NULL if iteration is already complete, otherwise locks `slab_mutex`, handles an empty list, chooses either the first, next, or terminal NULL entry, increments the next cache refcount when it is positive, and releases the previous active entry. If releasing the previous entry drops its refcount to the final destroyable state, `kmem_cache_destroy()` is called after unlocking. `bpf_iter_kmem_cache_destroy()` performs the same release logic for the current cached position.

Seq iteration starts at an absolute `loff_t` position rather than retaining the previous list entry outside the slab mutex. `kmem_cache_iter_seq_start()` scans `slab_caches` under `slab_mutex`, increments a positive refcount on the found entry, stores it in private state, and returns it. This can miss entries deleted while the lock is released, and the comment calls that out as rare and hard to avoid. `kmem_cache_iter_seq_next()` increments the seq position and delegates to the open-coded `next` kfunc. `kmem_cache_iter_seq_show()` builds a `bpf_iter__kmem_cache` context and invokes the attached BPF iterator program. `kmem_cache_iter_seq_stop()` invokes the program once more with a NULL cache at end-of-iteration when appropriate, then releases iterator state.

Registration happens at `late_initcall`. `bpf_kmem_cache_iter_init()` fills in the BTF ID for `struct kmem_cache` and registers target `"kmem_cache"` with `BPF_ITER_RESCHED`, one trusted nullable BTF pointer argument, seq operations, and fdinfo output.

## Dependencies

This file depends on BPF iterator registration APIs, BTF IDs, seq_file, slab internals (`struct kmem_cache`, `slab_caches`, `slab_mutex`), list traversal macros, and `kmem_cache_destroy()`. It also relies on the slab cache refcount convention that boot caches have negative refcounts and should not be touched.

## Integration Points

- BPF kfunc exposure is integrated through the common kfunc table in the broader BPF helpers infrastructure, which references `bpf_iter_kmem_cache_new`, `next`, and `destroy`.
- Iterator target registration integrates with the BPF iterator framework through `bpf_iter_reg_target()`.
- BPF iterator programs receive `struct bpf_iter_meta *` and nullable trusted `struct kmem_cache *` via the generated `DEFINE_BPF_ITER_FUNC(kmem_cache, ...)` signature.
- The seq_file path integrates with pinned or fd-backed BPF iterator links through the generic iterator file operations.
- Slab internals integrate through the global `slab_caches` list and `slab_mutex`.

## Risks

- Refcount handling is subtle because boot caches use negative refcounts, active caches should be incremented, and final refcount-one caches may need destruction after dropping the lock.
- The seq start-by-position strategy can skip entries if the list changes between operations. This is explicitly tolerated but should be understood by users of iterator output.
- Calling `kmem_cache_destroy()` after unlock avoids holding `slab_mutex`, but race assumptions depend on refcount transitions being correct.
- The file includes internal slab headers, so it is sensitive to changes in slab data structures and locking rules.
- Iterator context marks the cache pointer as trusted and nullable. Any mismatch between actual lifetime guarantees and verifier trust would be high impact.

## Test and Build Signals

- Build requires slab internals and BPF iterator support. BTF ID generation must include `struct kmem_cache`.
- Compile-time `BUILD_BUG_ON()` checks verify that BPF-visible opaque iterator state matches kernel state size and alignment.
- Runtime registration failure from `bpf_iter_reg_target()` would prevent the `"kmem_cache"` iterator target from existing.
- Useful tests include loading a BPF iterator over kmem caches, exercising both open-coded iterator kfuncs and seq iterator paths, validating end-of-iteration NULL callback behavior, and stressing cache creation/destruction while iterating to catch refcount and missed-entry behavior.
