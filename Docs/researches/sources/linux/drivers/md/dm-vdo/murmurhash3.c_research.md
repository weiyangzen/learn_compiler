# Research: sources/linux/drivers/md/dm-vdo/murmurhash3.c

## Purpose
`murmurhash3.c` provides a kernel-adapted MurmurHash3 x64 128-bit hash implementation. It computes a deterministic non-cryptographic 128-bit digest from arbitrary bytes and a 32-bit seed.

## Important APIs and Data Structures
- Public API: `murmurhash3_128(const void *key, int len, u32 seed, void *out)`.
- Helper `rotl64()` performs 64-bit rotate-left; `ROTL64` wraps it.
- Helper `fmix64()` applies the MurmurHash3 avalanche finalization.
- The output is two little-endian unaligned 64-bit words written to `out`.

## Control Flow
- The function processes full 16-byte blocks, loading two little-endian 64-bit words per block with `get_unaligned_le64()`.
- It applies MurmurHash3 constants and mixing rounds to `h1` and `h2`.
- A fallthrough switch handles the 0-15 trailing bytes into `k1` and `k2`.
- Finalization xors lengths, combines hash halves, avalanches both halves, combines again, and writes the result with `put_unaligned_le64()`.

## Dependencies
- Depends on Linux unaligned access helpers and kernel integer types.
- Header includes compiler and type support.

## Integration Points
- Intended for VDO/UDS hashing code that needs MurmurHash3-compatible 128-bit non-cryptographic hashes.
- Output format is little-endian and unaligned-safe for on-disk or packed structures that expect this implementation.

## Risks
- This is not cryptographic and should not be used for adversarial collision resistance.
- The `len` parameter is signed; negative lengths are not defended against and would corrupt block/tail behavior.
- Callers must provide at least 16 writable bytes at `out`.

## Test/Build Signals
- Build requires fallthrough support and unaligned helpers.
- Tests should compare known MurmurHash3 x64 128-bit vectors, unaligned input/output buffers, all tail lengths 0-15, and seed variation.
