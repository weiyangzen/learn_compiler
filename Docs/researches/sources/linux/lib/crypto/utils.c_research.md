# Research: sources/linux/lib/crypto/utils.c

## Purpose
This file provides a shared crypto-library utility implementation, currently the exported low-level XOR helper `__crypto_xor()`. It supports higher-level wrappers such as `crypto_xor()` and `crypto_xor_cpy()` without forcing every caller to duplicate alignment handling.

## Important APIs/Data Structures
The only exported API is `void __crypto_xor(u8 *dst, const u8 *src1, const u8 *src2, unsigned int len)`. It has no persistent data structures. It uses `get_unaligned()` and `put_unaligned()` when the architecture declares efficient unaligned access, and direct typed loads/stores otherwise after aligning relative pointer offsets.

## Control Flow
The function first computes relative alignment when unaligned access is not efficient. It peels leading bytes until `dst`, `src1`, and `src2` share the required relative alignment. It then processes 8-byte words on 64-bit builds when possible, then 4-byte words, then 2-byte words, and finally any trailing bytes. Each chunk computes `src1 ^ src2` and writes to `dst`, allowing `dst` to alias a source.

## Dependencies
The file depends on `<crypto/utils.h>` for declarations, `<linux/unaligned.h>` for safe unaligned helpers, and kernel config symbols `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS` and `CONFIG_64BIT`. It exports `__crypto_xor` with `EXPORT_SYMBOL_GPL`.

## Integration Points
The helper is intentionally not the preferred direct caller API; comments direct callers to `crypto_xor()` or `crypto_xor_cpy()`. It is a shared backend used by crypto modes and helpers that need bytewise XOR across buffers.

## Risks
Strict-alignment platforms rely on correct relative-alignment peeling before direct `u16`/`u32`/`u64` accesses. The function allows destination/source aliasing, so future changes must preserve load-before-store ordering. It is not constant-time with respect to length/alignment, but length and pointer alignment are not normally secret.

## Test/Build Signals
Build success validates exported declarations and config-dependent paths. Runtime signals would come from crypto algorithm tests that use XOR helpers, with likely symptoms including miscomputed block modes or alignment faults on strict-alignment architectures.
