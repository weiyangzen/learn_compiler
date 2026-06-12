# Research: sources/llvm-project/libc/src/__support/wctype/perfect_hash_map.h

## Purpose
This header implements the constexpr perfect-hash lookup machinery used by LLVM libc wide-character tables. It provides a generic `ptrhash::PtrHash` builder/lookup engine and a `PerfectHashMap<Capacity>` wrapper that maps `wint_t` keys to `wint_t` values without runtime probing or dynamic allocation.

## Important APIs/Data Structures
`ptrhash::PtrHash<n_, Key, ...>` stores a hash seed, per-bucket pilot bytes, and a remap table for slots above the logical key count. Its lookup API is `index(key)`, which hashes a key, derives a bucket, applies that bucket's pilot, computes a slot, and remaps any overflow slot into the dense `[0, n_)` range.

`PerfectHashMap<Capacity>` owns an `Entry entries[Capacity]` array and a `ptrhash::PtrHash<Capacity>`. Its constructor receives source key/value pairs plus a precomputed hasher, places each pair at `hasher.index(key)`, and exposes `find(key)`, `contains(key)`, and `size()`.

The build-side helpers include `PtrhashConfig<n>` for compile-time dimensions, `FastRand` for deterministic pilot search randomness, `BinaryHeap` for prioritizing larger buckets during placement, and `get_params(keys)` for constexpr pilot/remap generation. Constants such as `SHARDS`, `FXHASH_SEED`, and `BUCKET_IDX_NONE` define the current single-shard layout and sentinel behavior.

## Control Flow
Lookup is direct: `PerfectHashMap::find` calls `hasher.index`, checks the returned index against capacity, verifies that the stored entry key still matches the requested key, and returns the stored value only on an exact match. This final key check is the guard that lets non-member keys safely hash into occupied positions.

Hash generation starts in `compute_pilots`. It retries up to ten fixed seeds, hashes all keys, sorts them by part, builds each shard, and finally computes the remap table for unused slots. Shard building divides hashes into parts, then `build_part` sorts buckets by descending bucket length and searches for pilot bytes that place every bucket member into untaken slots. If direct placement fails, it chooses a pilot with the lowest collision score, evicts colliding buckets, and revisits them through the small heap until all buckets are placed or an eviction limit/failure is hit.

Slot computation uses multiply-high reduction through `UInt128`: `part(hx)` maps a hash to a part, `bucket(hx)` maps it to a bucket, and `slot_in_part_hp(hx, hp)` maps the hash plus pilot hash into a slot inside the part. `remap_free_slots` compresses physical slots into the logical table capacity so lookup returns indexes suitable for `entries[Capacity]`.

## Dependencies
The header depends on LLVM libc support headers rather than the C++ standard library directly: `cpp::array`, `cpp::optional`, `cpp::span`, `cpp::tuple`, `cpp::expected`, `cpp::string`, `cpp::type_traits`, `UInt128`, `LIBC_ASSERT`, `LIBC_INLINE`, `wint_t`, `size_t`, and math helpers for `ceil` and `log`. Optional debug logging is gated behind `DEBUGDEBUG` and includes `OSUtil/io.h`.

## Integration Points
Generated wctype mapping headers include this file and instantiate `PerfectHashMap` objects with generated pair arrays and precomputed `PtrHash` seed/pilot/remap data. Runtime consumers such as wide-character case conversion can then call `find` or `contains` on those generated maps in `LIBC_NAMESPACE_DECL::wctype_internal`.

The `get_params` path is the generator-facing integration point: scripts can feed a key array into the constexpr builder to obtain the seed, pilot array, and remap array that should be emitted into generated headers. The lookup-only constructor is the normal integration point for checked-in generated tables.

## Risks
The implementation is sensitive to compile-time dimensions. `get_parts`, `get_slots_per_part`, and the derived bucket/slot counts assume the load factor and single-shard configuration remain compatible with the input size. Bad seeds or difficult key distributions can make `compute_pilots` fail after ten tries.

Several arrays are statically sized from template parameters, so off-by-one mistakes in generated metadata would be compile-time or assertion-sensitive. `build_shard` uses a `const_cast` to construct a mutable span over pilot storage, which is safe only because the underlying pilot object is mutable in that path. `sort_buckets` counts bucket lengths in a fixed `cpp::array<size_t, 32>`, relying on assertions that bucket sizes stay within expected bounds.

The table is exact only for one-to-one code point mappings. Multi-character or locale-sensitive case mappings are outside this data structure's model.

## Test/Build Signals
Useful build signals are successful compilation of generated wctype headers that instantiate `PerfectHashMap`, especially with constexpr evaluation enabled. Runtime/unit signals should cover successful lookups for known mapped keys, `nullopt` for unmapped keys that collide into occupied slots, and boundary keys near the highest Unicode code points present in generated tables.

Generator-side tests should validate that `get_params` can construct pilots for each generated key set and that every source key indexes to a unique entry less than `Capacity`. Assertion-enabled builds are valuable because many structural assumptions are expressed through `LIBC_ASSERT`.
