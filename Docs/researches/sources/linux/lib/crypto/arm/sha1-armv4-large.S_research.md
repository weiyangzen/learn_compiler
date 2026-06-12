# Research: sources/linux/lib/crypto/arm/sha1-armv4-large.S

## Purpose
This ARM assembly file implements the SHA-1 block transform using a large, partially unrolled ARMv4-compatible routine derived from OpenSSL/Cryptogams. It accelerates SHA-1 compression for ARM builds.

## Important APIs/data structures
The exported function is `sha1_block_data_order`, which processes `r2` 64-byte blocks from input `r1` and updates the SHA-1 state at `r0`. Constants `.LK_00_19`, `.LK_20_39`, `.LK_40_59`, and `.LK_60_79` hold the four SHA-1 round constants. The stack stores the expanded message schedule.

## Control flow
The function saves registers, computes the input end pointer, loads the five SHA-1 state words, and loops over blocks. It handles message loading with byte assembly on pre-ARMv7 or word loads plus byte swaps on newer little-endian builds. It executes rounds 0-19, 20-39, 40-59, and 60-79 with folded loops and schedule expansion, then adds the working state back into the saved hash state and continues until all blocks are processed.

## Dependencies
It depends on `linux/linkage.h`, ARM assembler macros, `__LINUX_ARM_ARCH__`, endian defines, and the SHA-1 context layout used by generic code.

## Integration points
The Makefile links this object into `libsha1` for ARM when `CONFIG_CRYPTO_LIB_SHA1_ARCH` is enabled.

## Risks
SHA-1 is cryptographically weak for collision-resistant uses, though still used in legacy or HMAC contexts. The transform assumes callers handle padding and length encoding. Architecture-specific load paths and stack schedule offsets are fragile.

## Test/build signals
Build should cover ARMv4-compatible and ARMv7 configurations plus endian variants. Runtime tests should use SHA-1 known-answer vectors, multi-block messages, unaligned input, and HMAC-SHA1 consumers where applicable.
