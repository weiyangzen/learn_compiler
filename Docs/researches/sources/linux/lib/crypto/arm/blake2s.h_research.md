# Research: sources/linux/lib/crypto/arm/blake2s.h

## Purpose
This header exposes the ARM scalar BLAKE2s compression routine to the generic BLAKE2s implementation.

## Important APIs/data structures
It declares `void blake2s_compress(struct blake2s_ctx *ctx, const u8 *data, size_t nblocks, u32 inc);`, which is implemented in `arm/blake2s-core.S`. The relevant data structure is `struct blake2s_ctx`, defined by the generic BLAKE2s library.

## Control flow
The header contains no runtime logic. By providing the expected `blake2s_compress()` symbol, it causes the generic BLAKE2s code to use the ARM assembly compression implementation directly for block processing.

## Dependencies
It depends on the generic BLAKE2s context type being visible in the including C file and on `arm/blake2s-core.o` being linked when the architecture path is enabled.

## Integration points
The Makefile adds `CFLAGS_blake2s.o += -I$(src)/$(SRCARCH)` when `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH` is enabled and builds `arm/blake2s-core.o` for ARM.

## Risks
This is a declaration-only integration point, so the primary risks are ABI mismatch between C and assembly and missing object linkage. The assembly assumes a specific context layout, which this header does not enforce.

## Test/build signals
Successful ARM builds with `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH` verify symbol availability. Runtime digest vectors should confirm that the assembly compression function matches the generic implementation.
