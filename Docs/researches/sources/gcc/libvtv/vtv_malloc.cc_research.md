# Research: sources/gcc/libvtv/vtv_malloc.cc

## Purpose
This source implements VTV's custom allocator for protected metadata. It uses an obstack backed by page-aligned `mmap`/`VirtualAlloc` chunks so the runtime can later toggle whole pages containing vtable sets between read/write and read-only states.

## Important APIs/Data Structures
- Important globals are the protected `vtv_obstack`, `current_chunk`, `current_chunk_size`, and `malloc_initialized` plus the public statistics counters declared in `vtv_malloc.h`.
- Important functions are `__vtv_malloc_init`, `__vtv_malloc`, `__vtv_free`, `__vtv_malloc_protect`, `__vtv_malloc_unprotect`, `__vtv_count_mmapped_pages`, and the internal `change_protections_on_data_chunks`.

## Control Flow
`__vtv_malloc_init` verifies page-size assumptions and initializes the obstack allocator once. `__vtv_malloc` then allocates from that obstack, while `__vtv_free` is intentionally a no-op.
Protection changes walk the linked list of obstack chunks, coalesce adjacent ranges, and call `mprotect` or the Windows equivalent wrapper across those pages, recording timing and page counts.

## Dependencies
It depends on `vtv_utils.h`, `vtv_malloc.h`, `obstack.h`, OS virtual-memory APIs, and the protected-variable section machinery used elsewhere in VTV.

## Integration Points
This allocator underpins the hash sets in `vtv_set.h` and the symbol-unification map in `vtv_rts.cc`, so any bug here affects both registration and verification.

## Risks
- `__vtv_free` does not reclaim memory, so the design assumes low enough allocation churn that monotonic growth is acceptable.
- The code relies on page-size equality with `VTV_PAGE_SIZE`; a mismatch aborts the runtime early.
- `mmap(... ) == 0` is used as failure detection on POSIX even though `mmap` traditionally signals failure with `MAP_FAILED`; that historical coding style is worth scrutinizing.

## Test/Build Signals
The best signal is that the mempool positive/negative tests can allocate, read, write, and fault exactly when protections are toggled.
