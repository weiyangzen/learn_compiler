# Research: sources/linux/lib/xxhash.c

## Purpose
`xxhash.c` provides the kernel implementation of xxHash 32-bit and 64-bit non-cryptographic hash functions. It supports one-shot hashing and streaming 64-bit hashing for callers that need fast checksums or hash values without cryptographic guarantees.

## Important APIs and Data Structures
- One-shot APIs: `xxh32(input, len, seed)` and `xxh64(input, len, seed)`.
- Streaming 64-bit APIs: `xxh64_reset()`, `xxh64_update()`, and `xxh64_digest()`.
- Internal mixing helpers: `xxh32_round()`, `xxh64_round()`, and `xxh64_merge_round()`.
- `struct xxh64_state` is defined in `linux/xxhash.h` and stores accumulators, total length, temporary block storage, and temporary size.

## Control Flow
One-shot functions process input in large stripes first: 16-byte chunks for `xxh32()` and 32-byte chunks for `xxh64()`. Remaining 8-byte, 4-byte, and byte tails are folded into the hash, followed by avalanche finalization. The streaming API initializes accumulators from the seed, buffers partial data until 32-byte blocks are available, updates the four 64-bit lanes, and finalizes from the saved state plus tail buffer in `xxh64_digest()`.

## Dependencies
The file depends on unaligned little-endian load helpers, kernel errno, compiler/kernel types, `memcpy()`/`memset()`, module metadata, and `linux/xxhash.h`.

## Integration Points
Callers include compression, deduplication, data-structure hashing, or checksum-like code that needs deterministic fast hashes. The functions are exported to modules and are dual BSD/GPL licensed.

## Risks
- xxHash is not cryptographic and must not be used for authentication, secrecy, or adversarial collision resistance.
- `xxh64_update()` returns `-EINVAL` for NULL input even when length is nonzero; callers must handle error returns before digesting.
- Results are defined around little-endian unaligned reads; changing load behavior would alter compatibility.
- Streaming callers must reset state before update and avoid sharing a mutable state across concurrent writers.

## Test/Build Signals
- Build should export `xxh32`, `xxh64`, `xxh64_reset`, `xxh64_update`, and `xxh64_digest`.
- Tests should compare one-shot outputs against known vectors for empty, short, exact-block, multi-block, and tail-heavy inputs, and verify streaming updates match one-shot `xxh64()` across varied chunk boundaries.
