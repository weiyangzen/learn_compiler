# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_dense_map_info.h

## Purpose
This header defines key traits and bucket-pair support for sanitizer `DenseMap`.

## Important APIs/data structures
`detail::combineHashValue` combines two 32-bit hashes. `detail::DenseMapPair` is the default key/value bucket with `getFirst` and `getSecond` accessors. `DenseMapInfo<T>` is the trait template requiring empty key, tombstone key, hash, and equality operations. Specializations cover pointers, char and integer types, and `DenseMapPair<T, U>`.

## Control flow
There is no dynamic control flow beyond constexpr hash and equality routines. Pointer traits derive high sentinel pointer values shifted by a maximum assumed alignment, while integer traits reserve extreme values as empty and tombstone sentinels. Pair traits combine member sentinels and hashes recursively.

## Dependencies
The header depends on `sanitizer_common.h`, `sanitizer_internal_defs.h`, `sanitizer_type_traits.h`, and sanitizer forwarding utilities used by `DenseMapPair`.

## Integration points
`sanitizer_dense_map.h` uses these traits for hashing, probing, and sentinel detection. Runtime code defining custom key types must provide compatible `DenseMapInfo` specializations.

## Risks
Sentinel values are unavailable as real keys. Pointer traits assume no key type requires more than 4096-byte alignment without needing a complete type. Simple multiplication-based integer hashes may collide for adversarial patterns.

## Test/build signals
Signals include compile-time use with pointers, signed and unsigned integer keys, pair keys, forward-declared pointer types, and collision-heavy map tests that validate sentinel handling.
