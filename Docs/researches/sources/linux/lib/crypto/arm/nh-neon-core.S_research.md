# Research: sources/linux/lib/crypto/arm/nh-neon-core.S

## Purpose
This ARM NEON assembly file implements the NH almost-universal hash function used by Adiantum. It accelerates four NH passes over 16-byte strides.

## Important APIs/data structures
The exported function is `nh_neon(const u32 *key, const u8 *message, size_t message_len, __le64 hash[NH_NUM_PASSES])`. Register aliases represent the key pointer, message pointer, message length, output hash, four pass accumulators, four key vectors, and temporary message/key sums.

## Control flow
The function loads initial key vectors and zeroes four 128-bit accumulators. It processes full 64-byte groups through four `_nh_stride` macro calls, each loading a 16-byte message vector, loading a key vector, adding message words to rotated key vectors for the four passes, and accumulating 32x32-to-64 products with `vmlal.u32`. A remainder path handles 16, 32, or 48 bytes. Finally it horizontally sums each pass accumulator and stores four little-endian 64-bit hash values.

## Dependencies
It depends on NEON, Linux linkage macros, the NH ABI from the C header, and the guarantee that `message_len % 16 == 0`.

## Integration points
`arm/nh.h` declares this function and dispatches to it for messages at least 64 bytes when SIMD is usable.

## Risks
The assembly assumes length is a multiple of 16 and that the key schedule layout matches the C implementation. Endianness is expressed through `__le64` outputs and vector loads; tests must catch cross-endian issues. SIMD use requires caller bracketing.

## Test/build signals
Build requires ARM NEON support. Runtime tests should compare NH NEON with generic NH for 16-byte multiples, including 64-byte boundary cases and larger Adiantum-style inputs.
