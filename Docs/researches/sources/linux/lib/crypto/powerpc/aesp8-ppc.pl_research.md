# Research: sources/linux/lib/crypto/powerpc/aesp8-ppc.pl

## Purpose

`aesp8-ppc.pl` is a CRYPTOGAMS perlasm generator for PowerISA 2.07 AES acceleration. It emits PowerPC assembly for POWER8 vector crypto instructions, covering AES key schedule, single-block encrypt/decrypt, CBC, CTR32, and XTS paths for both 32-bit/64-bit and endian variants.

## Important APIs and Data Structures

- Generated public symbols include `aes_p8_set_encrypt_key`, `aes_p8_set_decrypt_key`, `aes_p8_encrypt`, `aes_p8_decrypt`, `aes_p8_cbc_encrypt`, `aes_p8_ctr32_encrypt_blocks`, `aes_p8_xts_encrypt`, and `aes_p8_xts_decrypt`.
- The script selects ABI operations such as `stdu`/`stwu`, `ld`/`lwz`, and `cmpld`/`cmplw` from the `flavour` argument.
- Constants include AES round constants, permutation masks, endian-adjusted tables, and mode-specific tweak/counter masks.
- Vector registers carry round keys, input/output blocks, CBC IVs, CTR counters, and XTS tweaks.

## Control Flow

The generator first validates the requested PowerPC flavour, locates `ppc-xlate.pl`, and streams generated assembly through that translator. Key setup expands 128/192/256-bit keys using `vcipherlast`-based S-box operations and writes aligned round-key material. Encrypt/decrypt routines load one block, apply `vcipher`/`vcipherlast` or inverse rounds, and store the result. Mode routines batch blocks, interleave vector rounds, update IV/counter/tweak state, and fall back to short-tail logic where required.

## Dependencies

It depends on Perl, `ppc-xlate.pl`, PowerISA vector crypto and VSX/VMX instructions, CRYPTOGAMS conventions, and kernel build rules that generate assembly from perlasm sources. Runtime use depends on callers enabling vector state and gating on CPU feature support.

## Integration Points

The generated symbols are consumed by the PowerPC AES implementation in the Linux crypto library/architecture glue. They integrate with AES block, CBC, CTR, and XTS API paths that pass kernel key schedules, IVs, counters, tweaks, and block counts.

## Risks

The script is sensitive to ABI flavour, endian conversions, stack layout, VRSAVE handling, and perlasm translation. AES mode loops are cryptographic hot paths; an off-by-one in block counts, counter carry, XTS tweak multiplication, or key schedule layout would silently corrupt ciphertext. Mis-gating vector use can clobber userspace or kernel vector state.

## Test and Build Signals

Build signals include successful perlasm generation for supported PowerPC flavours and assembler acceptance of POWER8 vector crypto instructions. Runtime signals include passing AES known-answer tests for 128/192/256-bit keys, CBC/CTR/XTS test vectors on big- and little-endian PowerPC, and no vector-state warnings under preemption/debug kernels.
