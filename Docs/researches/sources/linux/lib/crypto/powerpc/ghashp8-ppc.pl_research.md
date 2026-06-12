# Research: sources/linux/lib/crypto/powerpc/ghashp8-ppc.pl

## Purpose

`ghashp8-ppc.pl` is a CRYPTOGAMS perlasm generator for POWER8 GHASH acceleration. It emits assembly that uses `vpmsumd` carryless multiplication and vector reduction to implement GCM hash initialization, one-block multiplication, and multi-block GHASH.

## Important APIs and Data Structures

- Generated public symbols are `gcm_init_p8`, `gcm_gmult_p8`, and `gcm_ghash_p8`.
- The precomputed table contains the reduction constant, low half of H, twisted H, and high half of H.
- Vector registers hold the accumulator, hash key fragments, input block, reduction constant, zero vector, temporaries, and little-endian permutation mask.
- The script selects ABI save/restore instructions based on the PowerPC flavour.

## Control Flow

The script validates the flavour, locates `ppc-xlate.pl`, and pipes generated assembly through it. `gcm_init_p8()` loads H, applies endian adjustment on little-endian systems, computes the twisted GHASH key format, and stores table entries. `gcm_gmult_p8()` loads Xi and the table, performs polynomial products with `vpmsumd`, reduces the 256-bit intermediate, and writes Xi back. `gcm_ghash_p8()` repeats the same multiply/reduce loop over input blocks, XORing each block into the accumulator.

## Dependencies

It depends on Perl, `ppc-xlate.pl`, POWER8 VMX/VSX vector crypto support, VRSAVE handling, and callers that enable kernel VSX before entry.

## Integration Points

The generated symbols are declared and used by `gf128hash.h`. They provide the accelerated backend for GHASH prepare, multiply, and blocks operations in the Linux crypto library.

## Risks

GHASH is extremely sensitive to endian transforms and reduction constants. The table layout must match the fallback table built in `gf128hash.h`. The loop in `gcm_ghash_p8()` uses block-length arithmetic and speculative final-load structure that must not read beyond valid data in ways the caller cannot tolerate.

## Test and Build Signals

Build signals include successful generation for 32-/64-bit PowerPC flavours and assembler acceptance of `vpmsumd`. Runtime signals include GCM/GHASH known-answer tests, table-equivalence checks against C fallback, and cross-endian validation.
