# Research: sources/gcc/libvtv/vtv_map.h

## Purpose
This header implements `insert_only_hash_map`, the insert-only hash table used by VTV to unify multiple instances of the same compiler-generated vtable-map symbol name. It maps a synthesized byte-string key to an arbitrary value, most notably a pointer to the canonical set handle for that symbol.

## Important APIs/Data Structures
- The main data structure is `template<class T, class Alloc> class insert_only_hash_map` with nested `key_type` and `bucket_type`.
- Important methods are `create`, `destroy`, `put`, `find_or_add_key`, `get`, `destructive_copy`, and `key_type::equals`.
- Keys consist of length, hash, and trailing bytes; equality first compares the first 8 bytes with `load8bytes()` and then memcmp's the payload.

## Control Flow
The map uses open addressing with a power-of-two bucket count and quadratic-ish probing via increasing step sizes. `find_or_add_key` returns a stable value slot until a resize, while `put_internal` may grow the table by creating a doubled copy and re-inserting entries.

## Dependencies
It depends on `vtv_utils.h` for assertions, `<string.h>` for `memcmp`/`memset`, and an allocator object that supplies `alloc`/`dealloc` methods.

## Integration Points
In practice the runtime instantiates this template in `vtv_rts.cc` as the symbol-unification map from compiler-emitted vtable-map keys to canonical set handles.

## Risks
- It is insert-only by design: no deletion and no compaction, which matches VTV's lifetime assumptions but would be a poor general-purpose container.
- Values returned by `get` or `find_or_add_key` are only stable until the next resize, so callers need to avoid holding them across mutations.

## Test/Build Signals
Its strongest build signal is successful instantiation in `vtv_rts.cc` under `-fno-implicit-templates`, and its runtime signal is correct symbol canonicalization across multiple translation units.
