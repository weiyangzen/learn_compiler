# Research: sources/linux/lib/crypto/nh.c

## Purpose
`nh.c` implements the scalar fallback for the NH almost-universal hash variant used by Adiantum.

## Important APIs/Data Structures
- `nh(key, message, message_len, hash)` computes four parallel NH passes.
- `nh_arch()` is an optional architecture override hook.
- Uses constants `NH_NUM_PASSES`, `NH_PAIR_STRIDE`, and `NH_MESSAGE_UNIT`.
- Output is `__le64 hash[NH_NUM_PASSES]`.

## Control Flow
`nh()` first gives the architecture hook a chance to handle the whole request. The scalar loop processes one `NH_MESSAGE_UNIT` at a time, loads four little-endian message words, adds pass-specific key words, accumulates pairwise 32x32 products into four 64-bit sums, then writes little-endian sums.

## Dependencies
- Includes `crypto/nh.h`, export, kernel, module, and unaligned access headers.
- Includes an architecture header when `CONFIG_CRYPTO_LIB_NH_ARCH` is enabled.

## Integration Points
The exported GPL symbol is used by Adiantum-related crypto code. Optional architecture implementations can replace the scalar implementation per call.

## Risks
The function assumes `message_len` is a multiple of `NH_MESSAGE_UNIT`; there is no local tail handling. NH is explicitly not a cryptographic hash on its own.

## Test/Build Signals
Build exports `nh` and module metadata. Tests should compare scalar and architecture paths, cover multiple message units, zero-length messages, and known Adiantum NH vectors.
