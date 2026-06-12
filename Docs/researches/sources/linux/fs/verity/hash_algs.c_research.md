# Research: sources/linux/fs/verity/hash_algs.c

## Purpose
`hash_algs.c` defines the hash algorithms supported by fs-verity and implements hashing helpers used for Merkle tree construction, verification, file digest computation, and salted hashing.

## Important APIs/data structures
The global `fsverity_hash_algs[]` maps fs-verity hash IDs to crypto names, digest sizes, block sizes, and `HASH_ALGO_*` IDs. APIs include `fsverity_get_hash_alg()`, `fsverity_prepare_hash_state()`, `fsverity_hash_block()`, `fsverity_hash_buffer()`, and `fsverity_check_hash_algs()`. Supported algorithms in this file are SHA-256 and SHA-512.

## Control flow
`fsverity_get_hash_alg()` validates the fs-verity algorithm number. `fsverity_prepare_hash_state()` zero-pads salt to the hash compression block size, initializes the relevant SHA context, updates it with the padded salt, and returns a copied initial state. `fsverity_hash_block()` either hashes a whole Merkle block directly or resumes from a precomputed salted state. `fsverity_hash_buffer()` hashes arbitrary buffers. `fsverity_check_hash_algs()` runs init-time sanity checks over the table.

## Dependencies
The file depends on SHA-256/SHA-512 library functions, hash algorithm metadata, allocation helpers, and fs-verity constants. Kconfig selects the required crypto library support.

## Integration points
`open.c` validates descriptors and computes file digests through these helpers. `enable.c` and `verify.c` hash data and Merkle blocks. `signature.c`, `measure.c`, and BPF digest helpers report algorithm identifiers derived from `fsverity_hash_algs`.

## Risks
Algorithm table numbering is ABI-sensitive; index 0 is intentionally forbidden. The implementation assumes digest and compression block sizes are powers of two. Salt precomputation must preserve the exact fs-verity hashing format, because any change alters all Merkle roots and file digests. Unsupported algorithms must be rejected clearly to avoid ambiguous verification.

## Test/build signals
Init-time `BUG_ON()` checks catch malformed algorithm definitions. Functional tests should enable and verify files using SHA-256 and SHA-512, with and without salt, and compare measured digests against known vectors. Build coverage depends on selected SHA libraries.
