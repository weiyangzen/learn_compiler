# Research: sources/linux/lib/crypto/arm/blake2s-core.S

## Purpose
This ARM assembly file implements the BLAKE2s compression function using scalar ARM instructions. It accelerates BLAKE2s without NEON, which the comments state is not beneficial for this algorithm on ARM.

## Important APIs/data structures
The exported function is `blake2s_compress(struct blake2s_ctx *ctx, const u8 *data, size_t nblocks, u32 inc)`. It uses `struct blake2s_ctx` fields `h[8]`, `t[2]`, and `f[2]`. Macros include `_blake2s_quarterround`, `_blake2s_round`, endian byte-swap helpers, and load/store helpers for ARM architecture levels.

## Control flow
For each block, the function increments the 64-bit counter, copies the message block to the stack to simplify alignment and register pressure, initializes the BLAKE2s state with `h`, IV, counter, and flags, executes 10 rounds in the sigma order, folds the final state into the chaining value, updates the data pointer, sets later increments to 64, and loops for remaining blocks. A separate copy path handles misaligned message input.

## Dependencies
It depends on `linux/linkage.h`, ARM assembler helpers, endian configuration, and the BLAKE2s context layout expected by generic code.

## Integration points
`arm/blake2s.h` declares this function. The Makefile builds it into the always-built BLAKE2s support when `CONFIG_CRYPTO_LIB_BLAKE2S_ARCH` and ARM are enabled.

## Risks
Stack layout is dense and shared by message copies, state spills, and saved arguments. Any context layout change would break field offsets. Endian and unaligned-copy paths must remain equivalent.

## Test/build signals
Build under ARM, Thumb/ARM variants, and endian configurations is important. Runtime tests should compare BLAKE2s digests against generic vectors, including unaligned data and multi-block inputs.
