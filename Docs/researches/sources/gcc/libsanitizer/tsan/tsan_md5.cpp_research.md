# Research: sources/gcc/libsanitizer/tsan/tsan_md5.cpp

## Purpose
This file provides a self-contained MD5 implementation used by ThreadSanitizer. It is utility code rather than concurrency-model logic.

## Important APIs/Data Structures
- `MD5_CTX` holds bit counters, state words `a/b/c/d`, a staging buffer, and a 16-word block scratch area.
- Core functions: `MD5_Init`, `MD5_Update`, `MD5_Final`.
- Convenience wrapper: `md5_hash(const void *data, uptr size) -> MD5Hash`.
- Internal compression routine: `body`.
- Macro-defined round functions `F/G/H/I`, `STEP`, `SET`, and `GET`.

## Control Flow
- `md5_hash` constructs a local context, initializes it, feeds all data through `MD5_Update`, finalizes the digest, and returns the resulting `MD5Hash`.
- `MD5_Update` manages buffered partial blocks, updates the bit-count fields, and forwards full 64-byte chunks to `body`.
- `body` executes the four MD5 rounds over each block and accumulates the transformed state.
- `MD5_Final` appends padding and length fields, processes the last block, writes the digest bytes, and zeroes the context.

## Dependencies
- Only `tsan_defs.h` is included, mainly for `uptr`, `MD5Hash`, and sanitizer memory helpers.

## Integration Points
- Other TSan code can call `md5_hash` when it needs deterministic content hashing without pulling in external crypto libraries.
- The implementation relies on sanitizer-provided `internal_memcpy` and `internal_memset`, keeping it inside the runtime support environment.

## Risks
- This is a bespoke crypto implementation embedded in the runtime; maintenance burden is correctness, not security, since MD5 is not collision-resistant for adversarial use.
- The `SET` macro casts unaligned input words directly, so platform assumptions around endianness and unaligned access are baked in.

## Test/Build Signals
- The absence of target guards suggests it is intended to compile everywhere TSan does.
- Because it is deterministic pure utility code, regression testing is likely value-based rather than integration-heavy.

