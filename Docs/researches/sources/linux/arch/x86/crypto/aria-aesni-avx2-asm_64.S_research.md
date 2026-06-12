# Research: sources/linux/arch/x86/crypto/aria-aesni-avx2-asm_64.S

## Purpose
This file implements ARIA block encryption, decryption, and CTR keystream generation for x86-64 using AVX2, with both AES-NI-assisted and GFNI-assisted 32-block parallel kernels. It is the performance-critical backend used by the AVX2 glue module.

## Important APIs/Data Structures
- Public entry points: `aria_aesni_avx2_encrypt_32way`, `aria_aesni_avx2_decrypt_32way`, `aria_aesni_avx2_ctr_crypt_32way`, `aria_aesni_avx2_gfni_encrypt_32way`, `aria_aesni_avx2_gfni_decrypt_32way`, `aria_aesni_avx2_gfni_ctr_crypt_32way`.
- Internal helpers: `__aria_aesni_avx2_crypt_32way`, `__aria_aesni_avx2_ctr_gen_keystream_32way`, `__aria_aesni_avx2_gfni_crypt_32way`.
- The code expects ARIA context offsets such as `ARIA_CTX_enc_key`, `ARIA_CTX_dec_key`, and `ARIA_CTX_rounds` from generated asm offsets rather than declaring a local struct.
- Core macro families: byteslicing/debyteslicing, `aria_fo`, `aria_fe`, `aria_ff`, GFNI variants, and `inc_le128` for counter management.

## Control Flow
- Encrypt/decrypt wrappers load either the encryption or decryption round-key base, pack 32 input blocks into a bytesliced layout, call the internal round engine, then unpack and store results.
- `__aria_aesni_avx2_crypt_32way` executes the ARIA round schedule in bulk and branches on `ARIA_CTX_rounds` to select the 12-, 14-, or 16-round ending used for 128-, 192-, or 256-bit keys.
- CTR mode first expands one big-endian IV into 32 counters, with a fast path for no low-64 overflow and a carry-handling path for wraparound, then updates the caller's IV in place.
- CTR encryption reuses the encryption round keys to encrypt the generated counters and XORs the resulting keystream with the source buffer.
- The GFNI path mirrors the non-GFNI flow but swaps the S-box and affine-transform machinery for `gf2p8affineqb`-style transforms encoded in the macros.

## Dependencies
- Includes `linux/linkage.h`, `asm/frame.h`, `asm/asm-offsets.h`, and `linux/cfi_types.h`.
- Depends on the ARIA context layout defined elsewhere in the kernel crypto code.
- Depends on CPU feature gating in the glue layer; this file assumes AVX2 register state is usable and does not do feature checks itself.

## Integration Points
- Symbol names match declarations in `sources/linux/arch/x86/crypto/aria-avx.h`.
- The glue modules call the public entry points under `kernel_fpu_begin()` / `kernel_fpu_end()`.
- ECB and CTR request walkers in the C glue decide when to use this 32-way kernel versus 16-way or scalar fallbacks.

## Risks
- The byteslice register ordering is highly non-obvious; wrong wrapper ordering or future refactors can silently corrupt output.
- CTR correctness depends on careful big-endian counter handling and the overflow path in `__aria_aesni_avx2_ctr_gen_keystream_32way`.
- The round-count branches must stay synchronized with ARIA key-schedule semantics from the external context definition.
- In-kernel vector usage requires the surrounding caller to preserve FPU state correctly.

## Test/Build Signals
- The file exposes exactly the symbols consumed by the AVX2 ARIA glue and header declarations.
- Presence of both AES-NI and GFNI entry points signals that one object supports runtime dispatch from the C module.
- References to generated context offsets mean build failures will surface quickly if the ARIA context layout changes.
