# Research: sources/linux/lib/crypto/gf128hash.c

## Purpose

`gf128hash.c` implements GHASH and POLYVAL polynomial hash library APIs over GF(2^128), with generic constant-time multiplication and optional architecture acceleration.

## Important APIs and Data Structures

- `struct ghash_key`, `struct ghash_ctx`, `struct polyval_key`, and `struct polyval_ctx` store prepared hash keys, accumulators, and buffered partial blocks.
- `polyval_elem` is the internal little-endian field representation used by the generic multiplier.
- Exported APIs include `ghash_preparekey()`, `ghash_update()`, `ghash_final()`, `polyval_preparekey()`, `polyval_update()`, and `polyval_final()`.
- Generic helpers include carryless `clmul64()`, `polyval_mul_generic()`, `ghash_blocks_generic()`, and `polyval_blocks_generic()`.

## Control Flow

Key preparation converts raw GHASH or POLYVAL keys into the internal representation, using GHASH/POLYVAL conversion helpers when needed. Update functions fill an internal 16-byte buffer, process full blocks through the selected block routine, and retain trailing bytes. Finalization pads any partial block with zeros, folds it into the accumulator, converts the final accumulator to the public byte order, writes the output, and clears context state where appropriate.

## Dependencies

The file depends on `<crypto/gf128hash.h>`, endian/unaligned helpers, string helpers, module/export infrastructure, optional `CONFIG_ARCH_SUPPORTS_INT128`, and optional architecture functions selected by the crypto library build.

## Integration Points

GHASH feeds GCM-style authentication, while POLYVAL feeds AES-GCM-SIV/HCTR2-style users. Architecture code can replace multiplication/block functions while preserving the public key/update/final API. KUnit tests under the crypto tests directory provide vector-level coverage.

## Risks

GHASH and POLYVAL differ mainly by bit/byte representation; conversion mistakes silently produce incompatible tags. Partial-block buffering and zero padding must match the algorithms' definitions. The generic multiplication intentionally avoids table lookups for constant-time behavior, so replacing it with table-based code can introduce key-dependent timing.

## Test and Build Signals

Build signals include successful compilation with and without 128-bit integer support and with any arch backend. Runtime signals include `ghash_kunit.c` and `polyval_kunit.c` vectors passing, especially partial updates, empty messages, and cross-checks between generic and accelerated paths.
