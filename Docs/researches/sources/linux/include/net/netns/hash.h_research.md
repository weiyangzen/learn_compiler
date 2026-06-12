# Research: sources/linux/include/net/netns/hash.h

## Purpose
Provides a small helper for retrieving a namespace-specific hash salt.

## Important APIs/Data Structures
`net_hash_mix()` returns `net->hash_mix` as a `u32`.

## Control Flow
Hashing code calls the inline helper to mix per-namespace entropy into hash calculations.

## Dependencies
Depends on `struct net` from the network namespace header.

## Integration Points
Used by protocol hash tables that want namespace separation without accessing the field directly.

## Risks
The helper is only as strong as the initialization of `hash_mix`; reuse across namespaces would weaken hash isolation.

## Test/Build Signals
Build signal is trivial inline compilation. Runtime signal is namespace-specific hash distribution for tables using this salt.
