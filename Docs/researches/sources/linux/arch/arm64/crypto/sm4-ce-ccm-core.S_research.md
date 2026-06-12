# Research: sources/linux/arch/arm64/crypto/sm4-ce-ccm-core.S

## Purpose
This assembly file implements the SM4-CCM low-level primitives for arm64 Crypto Extensions. It provides CBC-MAC updates, CTR-mode payload encryption/decryption with parallel MAC accumulation, and the final tag masking step with `CTR0`.

## Important APIs/Data Structures
- Exported symbols are `sm4_ce_cbcmac_update`, `sm4_ce_ccm_enc`, `sm4_ce_ccm_dec`, and `sm4_ce_ccm_final`.
- `RMAC` holds the running MAC block, and `inc_le128` synthesizes sequential counter blocks from the caller-supplied CCM IV/counter.
- The implementation uses shared SM4 block macros from `sm4-ce-asm.h`.

## Control Flow
- `sm4_ce_cbcmac_update` consumes whole blocks, repeatedly encrypting the current MAC and XORing the next plaintext/AAD block.
- `sm4_ce_ccm_enc` loads the counter and MAC, processes full four-block groups by generating counters in parallel, encrypting them, XORing plaintext, and folding plaintext into the MAC state, then handles single blocks and byte tails.
- The tail path encrypts one final counter and updates both output and MAC byte-by-byte, shifting the temporary vector state after each consumed byte.
- `sm4_ce_ccm_dec` mirrors encryption but updates the MAC with decrypted plaintext instead of ciphertext semantics.
- `sm4_ce_ccm_final` encrypts both the MAC and `CTR0` block and XORs them so the caller gets the final CCM authentication tag.

## Dependencies
- Includes `linux/linkage.h`, `linux/cfi_types.h`, `asm/assembler.h`, and `sm4-ce-asm.h`.
- Requires arm64 Crypto Extension SM4 instructions and SIMD context already enabled by the caller.

## Integration Points
- Invoked by `sm4-ce-ccm-glue.c`, which formats the B0 block, prepares associated-data MAC state, manages walk traversal, and compares or appends the tag.
- Uses the same round-key layout produced by `sm4_ce_expand_key` in `sm4-ce-core.S`.

## Risks
- CCM mixes counter encryption and CBC-MAC sequencing; updating the MAC with the wrong data domain would break authentication compatibility.
- The byte-tail loops are delicate because they shift vector registers to expose one byte at a time; off-by-one bugs would only affect non-block-aligned messages.
- Counter increment logic assumes the caller has already set up the CCM IV layout correctly.

## Test/Build Signals
- The companion glue file registers `ccm(sm4)` only on SM4-capable hardware, so runtime use is feature-gated.
- Link-time symbol checking is straightforward because the C glue declares each exported routine explicitly.
- Kernel AEAD CCM self-tests are the main end-to-end validation path.
