# Research: sources/gcc/libvtv/vtv_set.h

## Purpose
This header implements `insert_only_hash_sets`, the specialized set structure used to store valid vtable pointers for each polymorphic class. The design is optimized for the VTV use case: many membership checks, insert-only growth, very small sets being common, and the need to work with pages that are toggled between read-only and writable states.

## Important APIs/Data Structures
- The primary abstraction is `template<typename Key, class HashFcn, class Alloc> class insert_only_hash_sets` with nested `insert_only_hash_set`.
- Small sets use compressed representations: `NULL` for empty, pointer-LSB-tagged singleton values for size 1, and heap-backed open-addressing tables for larger sets.
- Important operations are `create`, `resize`, `insert`, `contains`, and the internal `insert_no_resize`, `resize_if_necessary`, and `singleton_key` / `extract_singleton_key` helpers.
- Optional statistics counters track insertion, resize, probe counts, and set-size distributions.

## Control Flow
Membership checks first inspect the compressed representation: empty and singleton sets are handled without touching a heap table, while larger sets use open addressing with probe sequences derived from the hash function.
Insertion follows the same representation ladder: empty becomes singleton, singleton may grow into a minimal real table, and larger tables resize when their unused capacity drops below one quarter.
The file also documents the intended concurrency model: many lock-free readers with at most one writer in progress, backed by page-permission toggling and an external writer lock.

## Dependencies
It depends on `<algorithm>`, optional GCC atomics, `VTV_DEBUG_ASSERT`, and an allocator callable that returns raw storage for heap-backed tables.

## Integration Points
This is the in-memory representation used by `vtv_rts.cc` for every valid-vtable set. Registration APIs insert into it, verification APIs query it, and the allocator underneath is the protected-page pool from `vtv_malloc.cc`.

## Risks
- The compressed pointer/tagged representation is efficient but subtle; it assumes odd keys are reserved and aligned pointer values are available.
- The concurrency guarantee is intentionally narrow. If callers allow multiple writers into the same set simultaneously, the comments make clear that safety is not promised.
- There is no deletion path, which is acceptable for VTV metadata but means memory only grows over the program lifetime.

## Test/Build Signals
The most meaningful signals come from the registration stress tests and from successful verification in the broader runtime suite, because those tests drive both insertion and membership queries through the runtime entry points.
