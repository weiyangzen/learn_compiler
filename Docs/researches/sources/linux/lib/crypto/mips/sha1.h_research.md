# Research: sources/linux/lib/crypto/mips/sha1.h

## Purpose

`mips/sha1.h` provides an OCTEON hardware-accelerated SHA-1 block compression override with fallback to the generic SHA-1 block routine.

## Important APIs and Data Structures

- `sha1_blocks()` is the architecture-local block function selected by the SHA-1 implementation.
- `octeon_sha1_store_hash()` writes the five-word SHA-1 state into OCTEON hash registers.
- `octeon_sha1_read_hash()` reads the resulting hash registers back into `struct sha1_block_state`.
- `struct octeon_cop2_state` preserves coprocessor state while crypto instructions are enabled.

## Control Flow

`sha1_blocks()` checks `octeon_has_crypto()`. Without hardware, it delegates to `sha1_blocks_generic()`. With hardware, it enables OCTEON crypto, stores the current hash state, streams each 64-byte block through 64-bit block registers, starts SHA-1 on the final dword of each block, reads back the updated hash state, and disables crypto while restoring coprocessor state.

## Dependencies

The file depends on OCTEON crypto headers, the generic SHA-1 implementation providing `sha1_blocks_generic()`, `struct sha1_block_state`, SHA-1 block-size constants, and `memzero_explicit()` for temporary cleanup.

## Integration Points

When included by the SHA-1 library on MIPS/OCTEON, it overrides block compression while preserving the higher-level update/final code. It is transparent to SHA-1 callers.

## Risks

The code casts state and data to 64-bit pointers and relies on OCTEON supporting misaligned data. Coprocessor enable/disable must be balanced even under repeated block processing. Endianness and packing of the fifth SHA-1 word through `hash_tail` are correctness-sensitive.

## Test and Build Signals

Build signals include successful MIPS/OCTEON compilation with the generic fallback symbol available. Runtime signals include SHA-1 KUnit vectors passing on hardware and fallback paths, plus split-update tests that exercise multiple block calls.
