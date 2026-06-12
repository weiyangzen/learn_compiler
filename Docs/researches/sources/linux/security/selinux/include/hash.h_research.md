# Research: sources/linux/security/selinux/include/hash.h

## Purpose
`hash.h` provides a small inline hash helper for SELinux AVC-style keys. It mixes three 32-bit keys into a masked bucket index using a MurmurHash3-derived sequence.

## Important APIs/Data Structures
The only API is `static inline u32 av_hash(u32 key1, u32 key2, u32 key3, u32 mask)`. There are no exported data structures; constants and the local `mix()` macro implement the hash rounds.

## Control Flow
`av_hash()` initializes a zero hash, mixes each of the three inputs, runs final avalanche steps, then returns `hash & mask`. The caller supplies a mask, so this helper expects hash table sizing compatible with bitmask indexing.

## Dependencies
The header assumes `u32` is available from prior includes or including context. It has include guards but no explicit Linux type include.

## Integration Points
AVC cache code can use this helper to bucket decisions by source SID, target SID, and class or similar three-part keys. It is a low-level utility that must stay cheap because permission checks are hot path operations.

## Risks
Using `hash & mask` requires masks such as `size - 1` for power-of-two table sizes; arbitrary modulo-style sizes would bias or truncate incorrectly. Since the helper is inline in a header, changes affect all users at compile time.

## Test/Build Signals
Signals include successful compilation in each including translation unit, stable AVC cache distribution, and performance/cache statistics that do not show pathological clustering after key mix changes.
