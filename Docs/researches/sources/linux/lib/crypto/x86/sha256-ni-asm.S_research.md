# Research: sources/linux/lib/crypto/x86/sha256-ni-asm.S

## Purpose
This file implements SHA-256 acceleration using Intel SHA extensions. It contains both the normal block transform and a specialized two-buffer `finup` routine that computes two same-length final digests in parallel.

## Important APIs/Data Structures
The exported symbols are `sha256_ni_transform(struct sha256_block_state *state, const u8 *data, size_t nblocks)` and `sha256_ni_finup2x(const struct __sha256_ctx *ctx, const u8 *data1, const u8 *data2, int len, u8 out1[32], u8 out2[32])`. The transform uses XMM registers arranged as `ABEF` and `CDGH` state pairs, four rolling message vectors, and `sha256rnds2`, `sha256msg1`, and `sha256msg2`. The finup path relies on fixed offsets for `struct __sha256_ctx`: state at 0, bytecount at 32, and buffer at 40.

## Control Flow
`sha256_ni_transform` converts `nblocks` to an end pointer, loads and reorders the state, loops over blocks with four macro-generated groups of SHA extension rounds, adds the saved state, and stores back in generic order. `sha256_ni_finup2x` initializes two identical states from the context, handles any buffered partial block, interleaves block processing for `data1` and `data2`, then synthesizes SHA-256 padding and length blocks before writing both final digests in byte order.

## Dependencies
The file depends on `<linux/linkage.h>` and Intel SHA extension instructions. The two-buffer finup path depends on exact `struct __sha256_ctx` layout, which `sha256.h` protects with static assertions. Runtime gating and FPU guards are provided by `sha256.h`.

## Integration Points
`sha256.h` installs `sha256_ni_transform` as the primary block function when SHA-NI is present and enables `have_sha_ni`. The same static key controls `sha256_finup_2x_arch()`, which calls `sha256_ni_finup2x()` for suitable lengths to accelerate paired hashing workloads.

## Risks
State lane reorder and final digest byte order are correctness-sensitive. The finup routine has complex buffered-data and padding paths, including block-aligned, count-only, and 1-63 byte tail cases. It assumes `len` satisfies the wrapper constraints and that input buffers are long enough for its load strategy in the non-block-aligned path.

## Test/Build Signals
Build signals include both exported symbols and successful static assertions in `sha256.h`. Test signals include SHA-256 known-answer vectors through SHA-NI, paired finup comparisons against two independent generic hashes, lengths at 64, 65, 119, 120, and 65536 bytes, and contexts with every possible buffered byte count from 0 to 63.
