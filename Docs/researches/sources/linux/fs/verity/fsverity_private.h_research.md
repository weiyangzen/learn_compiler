# Research: sources/linux/fs/verity/fsverity_private.h

## Purpose
`fsverity_private.h` is the internal header for the fs-verity core. It defines implementation limits, hash/Merkle metadata structures, cached per-inode verity state, internal helper prototypes, logging macros, and config-dependent stubs.

## Important APIs/data structures
Key structures are `struct fsverity_hash_alg`, `union fsverity_hash_ctx`, `struct merkle_tree_params`, and `struct fsverity_info`. Important constants include `FS_VERITY_MAX_LEVELS` and `FS_VERITY_MAX_SIGNATURE_SIZE`. The header declares hash helpers, initialization/logging helpers, Merkle parameter and descriptor helpers, info-cache helpers, signature verification hooks, BPF init, and workqueue init.

## Control flow
There is no direct runtime control flow, but conditional sections choose real signature and BPF declarations versus no-op stubs based on config. The header centralizes cross-file calls so `enable.c`, `open.c`, `verify.c`, `measure.c`, `read_metadata.c`, and `signature.c` can share internal structures.

## Dependencies
It includes public `linux/fsverity.h`, rhashtable support, and fs-verity trace event declarations. Hash context types rely on SHA library headers pulled through the public/kernel include graph.

## Integration points
`struct fsverity_info` is the shared object tying together file opening, measurement, metadata reads, and data verification. `struct merkle_tree_params` is used by enable-time tree construction and read-time verification. Filesystem-facing APIs remain in public headers, while this private header coordinates the core implementation.

## Risks
Changing `FS_VERITY_MAX_LEVELS`, `merkle_tree_params`, or `fsverity_info` affects tree topology, memory usage, and verification logic. `FS_VERITY_MAX_SIGNATURE_SIZE` depends on descriptor sizing and must remain aligned with the public ABI. Stubs must preserve call semantics when optional features are disabled.

## Test/build signals
Build with BPF and built-in signatures both enabled and disabled to verify conditional declarations. Runtime signals are indirect: successful enable/open/measure/read_metadata/verify paths show shared structures are consistent.
