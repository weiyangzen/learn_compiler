# Research: sources/linux/net/ipv4/tcp_sigpool.c

## Purpose

`tcp_sigpool.c` provides a small shared pool of async hash algorithms plus per-CPU scratch buffers for TCP signature users. It lets TCP authentication code allocate a hash algorithm once, clone per-use hash transforms, serialize access to per-CPU scratch memory, and hash SKB payload data.

## Important APIs/Data Structures

- `struct sigpool_scratch` contains a local BH lock and an RCU-protected per-CPU scratch pointer.
- `struct sigpool_entry` stores a base `crypto_ahash`, algorithm name, `kref`, and `needs_key` flag.
- `cpool[]`, `cpool_populated`, and `cpool_mutex` manage up to `PAGE_SIZE / sizeof(struct sigpool_entry)` algorithms.
- Exported APIs are `tcp_sigpool_alloc_ahash()`, `tcp_sigpool_release()`, `tcp_sigpool_get()`, `tcp_sigpool_start()`, `tcp_sigpool_end()`, `tcp_sigpool_algo()`, and `tcp_sigpool_hash_skb_data()`.

## Control Flow

`tcp_sigpool_alloc_ahash()` takes the slow-path mutex, reserves per-CPU scratch space, reuses an existing matching algorithm if present, or allocates and clone-tests a new `crypto_ahash`. Existing entries are refcounted; a zero refcount can be reinitialized on reuse.

Scratch growth is handled by `sigpool_reserve_scratch()`. It allocates a replacement scratch buffer for every possible CPU, swaps pointers with `rcu_replace_pointer()`, frees old offline-CPU buffers immediately, and defers online old-buffer frees through `call_rcu()`.

Users call `tcp_sigpool_start()` with an id. It enters `rcu_read_lock_bh()`, clone-allocates the hash transform, allocates an `ahash_request`, takes the per-CPU local BH lock, and returns a request plus scratch pointer in `struct tcp_sigpool`. `tcp_sigpool_end()` releases the local lock, RCU BH read lock, request, and cloned transform.

`tcp_sigpool_release()` drops a reference and schedules work when the last user leaves. The cleanup work frees zero-ref entries and, if no active entries remain, frees all scratch buffers. `tcp_sigpool_hash_skb_data()` feeds the TCP payload, page frags, and nested SKB fragments into the active ahash request.

## Dependencies

The file depends on Linux crypto ahash APIs, krefs, percpu storage, local locks, RCU, CPU hotplug read locking, workqueues, mutexes, SKB fragment traversal, scatterlists, and TCP header helpers.

## Integration Points

- Intended for TCP authentication code that needs reusable hash transforms and temporary scratch space.
- The RCU-protected scratch buffers pair with `tcp_sigpool_start()`/`tcp_sigpool_end()` so buffers remain valid during a hashing section.
- Cleanup runs asynchronously on `system_wq` through `DECLARE_WORK`.
- `tcp_sigpool_hash_skb_data()` integrates directly with TCP output SKBs by skipping the TCP header and hashing payload bytes.

## Risks

- Callers must balance `tcp_sigpool_start()` with `tcp_sigpool_end()` or leak locks, RCU read sections, and crypto objects.
- `tcp_sigpool_release()` and `tcp_sigpool_get()` trust valid ids; invalid ids only warn and return.
- Scratch resizing is subtle: RCU grace periods protect old buffers, and local BH locking protects per-CPU use.
- `tcp_sigpool_hash_skb_data()` returns `1` for crypto update failures rather than a negative errno, so callers must treat any nonzero as failure.
- Pool capacity is limited by page size and entry size; too many algorithms return `-ENOSPC`.

## Test/Build Signals

- Build requires `crypto/hash.h` and kernel crypto ahash support.
- Tests should allocate the same algorithm twice, verify refcount reuse, grow scratch sizes, start/end on multiple CPUs, release to cleanup, and hash linear, paged, and fragmented SKBs.
- KASAN, lockdep, and RCU debug are useful for scratch replacement and local-lock balance issues.
