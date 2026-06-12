# Research: sources/linux/lib/crypto/arm/blake2b.h

## Purpose
This header provides the ARM NEON dispatch layer for BLAKE2b compression. It lets the generic BLAKE2b code call a local `blake2b_compress()` that chooses NEON when safe and falls back to generic compression otherwise.

## Important APIs/data structures
It declares `blake2b_compress_neon(struct blake2b_ctx *ctx, const u8 *data, size_t nblocks, u32 inc)`. It defines a `have_neon` static key, `blake2b_compress()`, and `blake2b_mod_init_arch()`.

## Control flow
`blake2b_compress()` first checks the NEON static key and `may_use_simd()`. If either fails, it calls `blake2b_compress_generic()`. Otherwise it processes the request in chunks of at most `SZ_4K / BLAKE2B_BLOCK_SIZE` blocks, enters `scoped_ksimd()`, calls the NEON compression routine, advances the data pointer, and repeats until all blocks are processed. Initialization enables `have_neon` when `elf_hwcap` reports `HWCAP_NEON`.

## Dependencies
The header depends on ARM NEON/SIMD headers, jump labels, `elf_hwcap`, `HWCAP_NEON`, and the generic BLAKE2b implementation symbols.

## Integration points
`Makefile` adds this header to `blake2b.o` include search for ARM arch builds and links `arm/blake2b-neon-core.o`.

## Risks
The chunking policy is there to bound SIMD sections and permit rescheduling; removing it can increase latency. Static key initialization must happen before performance-sensitive calls. The NEON function assumes kernel SIMD state is active.

## Test/build signals
Build requires `CONFIG_CRYPTO_LIB_BLAKE2B_ARCH`, ARM, and `KERNEL_MODE_NEON`. Tests should compare generic and NEON outputs and exercise calls from contexts where `may_use_simd()` returns false.
