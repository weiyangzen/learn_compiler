# Research: sources/linux/crypto/md4.c

## Purpose
Implements the legacy MD4 hash as a `shash` algorithm. The file contains the full transform, incremental update logic, MD-style padding/finalization, and algorithm registration needed to expose MD4 through the kernel Crypto API.

## Important APIs/data structures
`struct md4_ctx` stores the four-word hash state, the 16-word block buffer, and the total byte count. The compression function is `md4_transform()`, with boolean round helpers `F`, `G`, and `H`. Public-facing shash callbacks are `md4_init()`, `md4_update()`, and `md4_final()`, all bound into a single `struct shash_alg alg` descriptor.

## Control flow
Initialization seeds the standard RFC 1320 IV constants. `md4_update()` appends incoming bytes into the block buffer, running `md4_transform_helper()` whenever a full 64-byte block becomes available. `md4_final()` appends the `0x80` bit, zero padding, and the 64-bit bitcount, processes the last block or blocks, then writes the little-endian digest to the caller's output buffer.

## Dependencies
Depends only on the internal hash registration API and basic kernel facilities such as string helpers and byte-order macros. Unlike the newer library-backed digest wrappers in this directory, MD4 keeps its own compression logic locally rather than calling an external generic hash library.

## Integration points
Registers one shash algorithm under the `md4` name and can therefore back generic digest requests or HMAC constructions implemented above the shash layer. It is self-contained, so there are no extra child transforms or template dependencies beyond the Crypto API registration system.

## Risks
MD4 is cryptographically obsolete, so the main risk is policy misuse rather than implementation novelty. The update/final path manually handles buffering and length encoding, which is the classic source of edge bugs around exact-block and near-block-boundary messages. Because the implementation is local, any transform bug here directly affects all MD4 users.

## Test/build signals
Build success requires the shash descriptor to compile and register cleanly. Runtime signals are correct digest outputs for standard MD4 vectors, especially messages that exercise single-block, multi-block, and final-padding edge cases.
