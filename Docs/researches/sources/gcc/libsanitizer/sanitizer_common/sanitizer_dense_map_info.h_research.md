# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_dense_map_info.h

## Purpose
This header defines the key traits that make `DenseMap` work. It supplies empty-key and tombstone-key sentinels, hash functions, and equality predicates for the key types sanitizer runtimes commonly use.

## Important APIs/Data Structures
The core pieces are `detail::combineHashValue`, `detail::DenseMapPair`, the unspecialized `DenseMapInfo<T>` template, pointer specializations, integer specializations, and the `DenseMapInfo<detail::DenseMapPair<T, U>>` adapter that composes two child trait sets.

## Control Flow
There is no dynamic algorithm beyond constexpr hashing/equality. Traits return fixed sentinel values, derive hash values from the input key, and in the pair case combine the child hashes and equalities.

## Dependencies
It depends on sanitizer common definitions, internal defs, and sanitizer type traits for forwarding and triviality support.

## Integration Points
`sanitizer_dense_map.h` relies on these trait specializations by default, and custom sanitizer containers can also reuse `detail::DenseMapPair` as a bucket representation.

## Risks
Sentinel-based hashing reserves special values that cannot be used as ordinary keys. The pointer specialization assumes no key type needs more than 4096 bytes of alignment, and that tradeoff is what lets it work with forward-declared pointee types.

## Test/Build Signals
The file is compile-time trait metadata. Successful `DenseMap` instantiation for pointers, integers, and composed pair keys is the main validation signal.
