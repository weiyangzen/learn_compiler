# Research: sources/linux/block/bio-integrity.c

## Purpose
This is the core implementation of bio integrity payload management. It decides when integrity handling is required, allocates and frees metadata buffers, sets up default checksum/reference-tag checks, maps user-provided integrity payloads into bios, advances/trims integrity iterators as bios progress, and initializes the fallback mempool used for metadata buffering.

## Important APIs/Data Structures
- `struct bio_integrity_alloc` is the heap allocation layout used by `bio_integrity_alloc()` for a variable-length `bio_integrity_payload` plus embedded integrity bvec array.
- `__bio_integrity_action()` encodes the main policy decision for reads and writes, including offload-capable devices and zeroing requirements.
- `bio_integrity_alloc_buf()`, `bio_integrity_free_buf()`, `bio_integrity_init()`, and `bio_integrity_free()` manage kernel-owned integrity payload storage and attachment to a bio.
- `bio_integrity_setup_default()` seeds integrity-check flags and the starting reference-tag seed from the bio's sector.
- `bio_integrity_map_user()` and `bio_integrity_map_iter()` are the main user-facing mapping paths for explicit integrity payloads coming from iterators or `uio_meta`.
- `bio_integrity_advance()` and `bio_integrity_trim()` keep the integrity iterator aligned with the data iterator after partial completion or split/trim operations.

## Control Flow
The policy entry point is `__bio_integrity_action()`, which inspects the bio opcode and the target device's `struct blk_integrity` settings to decide whether to allocate metadata, zero it, and/or verify it. Once a caller decides to attach integrity state, `bio_integrity_alloc()` or `bio_integrity_init()` installs a `bio_integrity_payload` on the bio and sets `REQ_INTEGRITY`. Kernel-generated metadata uses `bio_integrity_alloc_buf()` to obtain storage either from `kmalloc` or, on failure, from the `integrity_buf_pool` mempool. Explicit user metadata follows the longer path through `bio_integrity_map_user()`: it extracts user pages from an `iov_iter`, coalesces them into bvecs, decides whether the queue geometry requires copying, and either pins the user pages directly or bounces into a private buffer via `bio_integrity_copy_user()`. `bio_integrity_map_iter()` layers `uio_meta` semantics on top by limiting the iterator to the current data range and copying integrity flags and seed into the payload. Once I/O begins to complete or a bio is split, `bio_integrity_advance()` and `bio_integrity_trim()` maintain the integrity iterator so later verification or cloning still targets the correct metadata extent.

## Dependencies
The file depends on `<linux/blk-integrity.h>`, `<linux/t10-pi.h>`, and the internal block declarations in `blk.h`. It uses generic bio helpers, iterator extraction helpers, page pin/unpin APIs, queue limits such as `queue_max_integrity_segments()`, and the mempool/slab allocator. Several paths assume the presence of `struct blk_integrity` methods and sizing helpers provided elsewhere in the block integrity subsystem.

## Integration Points
This file is the shared substrate for both `bio-integrity-auto.c` and `bio-integrity-fs.c`, and for any block user that explicitly maps integrity metadata from userspace. The core bio layer calls `bio_integrity_advance()` and `bio_integrity_trim()` from `__bio_advance()`, `bio_split()`, and `bio_trim()`, so integrity state stays synchronized with normal bio data movement.

## Risks
The user-mapping paths are complex and combine page pinning, optional bouncing, segment merging, and iterator advancement; mistakes here can corrupt metadata or leak pinned pages. The action policy in `__bio_integrity_action()` also carries confidentiality implications because it decides when to zero buffers before writing metadata to disk. Another subtle risk is the interaction with bio crypto: the file explicitly rejects integrity payloads on bios with crypt contexts, so callers must not try to combine those features implicitly.

## Test/Build Signals
Build signals include the `subsys_initcall` that initializes `integrity_buf_pool` and the exported helpers used by other block and filesystem code. Runtime signals include successful mapping of user integrity vectors, correct trimming and advancement during bio splitting, and proper fallback to the mempool when direct metadata allocation fails.
