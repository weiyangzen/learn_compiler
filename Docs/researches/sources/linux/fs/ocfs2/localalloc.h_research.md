# Research: sources/linux/fs/ocfs2/localalloc.h

## Purpose
Declares the OCFS2 local allocation API used by mount, allocation, recovery, shutdown, and delayed re-enable paths.

## Important APIs/data structures
- `ocfs2_load_local_alloc()` and `ocfs2_shutdown_local_alloc()` manage the localalloc inode lifecycle for the mounted slot.
- `ocfs2_la_set_sizes()` and `ocfs2_la_default_mb()` determine window sizing.
- `ocfs2_begin_local_alloc_recovery()` and `ocfs2_complete_local_alloc_recovery()` support two-phase recovery for a failed slot.
- `ocfs2_alloc_should_use_local()` tells allocation code whether a request is eligible for the local window.
- `ocfs2_reserve_local_alloc_bits()`, `ocfs2_claim_local_alloc_bits()`, and `ocfs2_free_local_alloc_bits()` expose reservation, claim, and rollback/free operations.
- `ocfs2_local_alloc_seen_free_bits()` and `ocfs2_la_enable_worker()` support throttling recovery.

## Control flow
The header has no runtime control flow. It defines the sequence used by allocation code: check eligibility, reserve under the localalloc inode, claim bits inside a journal transaction, and free claimed bits if the caller rolls back.

## Dependencies
The prototypes require `struct ocfs2_super`, `struct ocfs2_dinode`, `struct ocfs2_alloc_context`, `handle_t`, `struct work_struct`, and fixed-width integer types from surrounding kernel and OCFS2 includes.

## Integration points
Included by allocation paths, journal recovery, mount/shutdown code, and extent movement code that may need to free locally claimed clusters on failure. It is the boundary between global allocation policy and per-slot bitmap windows.

## Risks
Callers must respect ownership of returned inode/buffer references in allocation contexts. Recovery callers must pass the copied dinode from begin to complete or free it on failure. Localalloc is optional and can be disabled, so allocation code must retain a global bitmap path.

## Test/build signals
Compile allocation, journal, and superblock code with localalloc enabled. Runtime coverage should include localalloc-disabled mounts, requested localalloc size clamping, allocation rollback through `ocfs2_free_local_alloc_bits()`, and recovery completion after simulated node failure.
