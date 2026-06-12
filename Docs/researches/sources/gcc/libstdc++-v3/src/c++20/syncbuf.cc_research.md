# Research: sources/gcc/libstdc++-v3/src/c++20/syncbuf.cc

## Purpose
Implements the internal mutex sharding helper used by `<syncstream>` / sync buffer facilities to serialize access by object identity.

## Important APIs/Data Structures
- `mutex& __syncbuf_get_mutex(void* __t)`
- Static mutex array `__m[16]`
- `_Hash_impl::hash(__t)` based keying with mask `0xf`

## Control Flow
When threading support is enabled, the function hashes the supplied pointer, masks it to 16 buckets, and returns the corresponding static mutex. There is no per-object allocation; unrelated sync buffers can share a mutex bucket.

## Dependencies
- Includes `<syncstream>`, `<mutex>`, and `<bits/functional_hash.h>`.
- Entire implementation is gated by `_GLIBCXX_HAS_GTHREADS`.

## Integration Points
This is a tiny but central helper for the sync buffer implementation because it provides a stable lock choice without storing a mutex in every object. It integrates with higher-level syncstream classes elsewhere in libstdc++.

## Risks
- Hash bucketing intentionally allows collisions, so unrelated objects may contend on the same mutex.
- With threads disabled, the helper is absent entirely, so callers must be compiled consistently with the threading configuration.

## Test/Build Signals
- Compiled into the hosted C++20 convenience library according to the Makefiles.
- `_GLIBCXX_HAS_GTHREADS` is the decisive feature gate for symbol emission.
