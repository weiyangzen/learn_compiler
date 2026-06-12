# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_md5.cpp

## Purpose
This file provides a small internal MD5 implementation used by TSan to compute `MD5Hash` values from arbitrary byte ranges. It is self-contained in namespace `__tsan` and avoids external crypto dependencies.

## Important APIs/Data Structures
Internal data structures include `MD5_CTX`, containing bit counters, state words `a/b/c/d`, a 64-byte buffer, and a 16-word block. The main functions are `MD5_Init`, `MD5_Update`, `MD5_Final`, the compression helper `body`, and the public internal helper `md5_hash(const void *data, uptr size)`.

## Control Flow
`md5_hash` initializes a context, feeds input through `MD5_Update`, finalizes into `MD5Hash`, and returns it. `MD5_Update` maintains byte counters, fills partial blocks, compresses full 64-byte chunks through `body`, and buffers remaining bytes. `MD5_Final` appends MD5 padding and length, processes the final block, writes the little-endian digest, and clears the context.

## Dependencies
It includes `tsan_defs.h` for TSan integer types, `MD5Hash`, and internal memory helpers such as `internal_memcpy` and `internal_memset`.

## Integration Points
The file is an internal utility rather than an interceptor. Other TSan components can use `md5_hash` for stable content hashing, report identity, suppressions, or metadata fingerprints depending on declarations in the surrounding TSan definitions.

## Risks
The implementation assumes little-endian unaligned word reads via pointer casts in `SET`; portability depends on supported TSan targets tolerating that. MD5 is not cryptographically secure, so it should only be used for non-adversarial identity/hash purposes. Counter sizing uses `unsigned long`, so unusual platforms deserve scrutiny.

## Test/Build Signals
Tests should compare `md5_hash` output against known MD5 vectors for empty input, short strings, exact 64-byte input, multi-block input, and inputs crossing padding boundaries. Build signals include warning-free compilation under supported architectures and sanitizers.
