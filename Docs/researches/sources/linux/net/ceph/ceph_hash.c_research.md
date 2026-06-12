# Research: sources/linux/net/ceph/ceph_hash.c

## Purpose
Provides string hash implementations used by Ceph metadata and placement-related code.

## Important APIs and Data Structures
Exports `ceph_str_hash()` and `ceph_str_hash_name()`. Internal algorithms are `ceph_str_hash_rjenkins()` and `ceph_str_hash_linux()`. The `mix` macro implements Robert Jenkins 32-bit mixing.

## Control Flow
The Jenkins hash consumes 12-byte chunks, mixes internal `a`, `b`, and `c` state, handles a tail of up to 11 bytes, and returns `c`. The Linux hash iteratively folds each byte into an unsigned long. `ceph_str_hash()` dispatches by Ceph hash type and returns `-1` for unknown types.

## Dependencies
Uses Ceph type constants such as `CEPH_STR_HASH_LINUX` and `CEPH_STR_HASH_RJENKINS`, plus module export support.

## Integration Points
Callers select a hash function by type id and can render the type with `ceph_str_hash_name()`. This must match user-space and cluster-side expectations for hashed names.

## Risks
Hash outputs are compatibility-sensitive; changing arithmetic, signedness, or tail handling would remap objects/names. Returning `-1` from an unsigned function yields all bits set for unknown types, so callers should validate type ids.

## Test/Build Signals
Builds with `ceph_hash.o`. Test vectors for Linux and rjenkins hashes are the key signal, ideally compared against known Ceph user-space outputs across short, 12-byte, and long strings.
