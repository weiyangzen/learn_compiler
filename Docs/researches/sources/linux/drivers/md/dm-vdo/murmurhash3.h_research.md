# Research: sources/linux/drivers/md/dm-vdo/murmurhash3.h

## Purpose
`murmurhash3.h` declares the VDO/UDS MurmurHash3 128-bit hashing function.

## Important APIs and Data Structures
- `murmurhash3_128(const void *key, int len, u32 seed, void *out)` hashes `len` bytes from `key` with `seed` and writes a 128-bit result to `out`.
- No data structures are exported; the implementation is stateless.

## Control Flow
- Callers pass input pointer, length, seed, and output buffer. The implementation performs all mixing synchronously and returns void.

## Dependencies
- Includes Linux compiler and type headers for kernel-compatible declarations.

## Integration Points
- Used by hashing utilities or index code requiring the MurmurHash3 algorithm.
- Header license notes LGPL/public-domain provenance distinct from most GPL-only VDO files.

## Risks
- The API does not expose output size; callers must know to provide 16 bytes.
- The header does not document non-cryptographic limitations, so callers should rely on implementation knowledge.

## Test/Build Signals
- Build validation is simple: include the header and link against `murmurhash3.c`.
- Functional tests should use known vectors and verify deterministic output across architectures.
