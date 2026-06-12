# Research: sources/linux/lib/siphash.c

## Purpose
`siphash.c` implements SipHash2-4 for keyed 64-bit pseudo-random hashing and HalfSipHash/SipHash1-3 style 32-bit variants for hash-table use. It provides fast fixed-argument helpers and byte-buffer hashing with aligned and unaligned paths.

## Important APIs/Data Structures
- Key types are `siphash_key_t` and `hsiphash_key_t` from `linux/siphash.h`.
- Buffer APIs include `__siphash_aligned()`, `__siphash_unaligned()`, `__hsiphash_aligned()`, and `__hsiphash_unaligned()`.
- Fixed-input helpers include `siphash_1u64()` through `siphash_4u64()`, `siphash_1u32()`, `siphash_3u32()`, and `hsiphash_1u32()` through `hsiphash_4u32()`.
- Macro blocks `PREAMBLE`/`POSTAMBLE` and `HPREAMBLE`/`HPOSTAMBLE` set up and finalize state.

## Control Flow
The buffer hash functions initialize SipHash state from constants and key words, process full little-endian words through one or two SipHash rounds, fold remaining tail bytes into the length-tagged final block, then run finalization rounds and return the mixed result. The unaligned variants use `get_unaligned_le*()`, while aligned variants use direct little-endian loads when unaligned access is not efficient. HalfSipHash differs by word width: on 64-bit builds it uses a SipHash1-3 style 64-bit state and returns 32 bits; on 32-bit builds it uses true 32-bit HalfSipHash state.

## Dependencies
The file depends on `linux/siphash.h`, unaligned access helpers, endian conversion helpers, `BITS_PER_LONG`, `CONFIG_HAVE_EFFICIENT_UNALIGNED_ACCESS`, and optional dcache word-at-a-time zero-padding.

## Integration Points
Kernel hash tables and security-sensitive keyed hashing code use these exports to avoid predictable hash collisions. Architecture and config choices determine whether callers route to aligned or unaligned implementations through inline wrappers in the header.

## Risks
SipHash and HalfSipHash have different security goals; comments explicitly describe HalfSipHash/SipHash1-3 as unsuitable for secure PRF use. Tail-byte handling and endian conversion must remain exact for stable cross-architecture results. The fixed-argument helper `siphash_3u32()` contains two consecutive `v3 ^= combined;` operations before rounds in this source snapshot, which is a notable review point because it cancels the first XOR if unintentional.

## Test/Build Signals
Tests should compare against known SipHash and HalfSipHash vectors on both 32-bit and 64-bit builds, with aligned and unaligned buffers and every tail length. Build signals include the efficient-unaligned and dcache word-access configurations. No local selftest is present in the listed files.
