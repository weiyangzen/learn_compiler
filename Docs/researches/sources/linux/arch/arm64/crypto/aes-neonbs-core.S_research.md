# Research: sources/linux/arch/arm64/crypto/aes-neonbs-core.S

## Purpose
This assembly file implements the NEON bit-sliced AES backend for arm64. It provides bulk encryption and decryption helpers that process up to eight blocks at a time and specialized entry points for ECB, CBC decrypt, CTR, and XTS paths used by the C glue layer.

## Important APIs/Data Structures
- Exported entry points are `aesbs_convert_key`, `aesbs_ecb_encrypt`, `aesbs_ecb_decrypt`, `aesbs_cbc_decrypt`, `aesbs_ctr_encrypt`, `aesbs_xts_encrypt`, and `aesbs_xts_decrypt`.
- The file is macro-heavy: `sbox`, `inv_sbox`, `mul_gf4`, `mul_gf16_2`, `inv_gf256`, and row/column transform helpers encode the AES round math in bit-sliced form.
- Register aliases `rounds` and `bskey` carry the round count and converted bit-sliced round-key pointer across helper calls.
- `frame_push` and `frame_pop` from `asm/assembler.h` manage callee-saved registers for public entry points.

## Control Flow
- `aesbs_convert_key` transforms a standard expanded AES key schedule into the bit-sliced layout consumed by the vector rounds.
- `aesbs_encrypt8` and `aesbs_decrypt8` are the core eight-block workers: they bitslice input blocks, iterate through AES rounds, and then un-bitslice results.
- The `__ecb_crypt` macro wraps those workers with load/store logic that supports partial groups smaller than eight blocks.
- `aesbs_cbc_decrypt` preserves input ciphertext blocks in temporary registers, decrypts them in bulk, XORs with the IV or previous ciphertext, and writes back the next IV.
- `__xts_crypt8` derives tweak values for eight lanes, XORs them pre/post cipher, and stores the next tweak for the caller.
- `aesbs_ctr_encrypt` constructs eight consecutive counter blocks from the caller IV, encrypts them, XORs with plaintext/ciphertext, and stores the updated counter.

## Dependencies
- Includes `linux/linkage.h`, `linux/cfi_types.h`, and `asm/assembler.h`.
- Assumes NEON/ASIMD state is already enabled by the caller.
- Depends on the Linux arm64 assembler macro environment for endian helpers, stack frames, and symbol annotations.

## Integration Points
- Called only from `aes-neonbs-glue.c`, which handles key expansion, scatterwalk iteration, fallback for unsupported tails, and crypto algorithm registration.
- Shares ABI expectations with generic AES code: standard round counts, 16-byte blocks, and in-place capable buffers.
- The XTS and CTR entry points rely on the glue layer to manage first-use tweak encryption and tail handling.

## Risks
- Correctness depends on the bit-sliced key conversion matching the lane ordering expected by the encrypt/decrypt workers.
- CBC and XTS paths carry state across block groups in vector registers; off-by-one errors in tail handling or IV/tweak updates would silently corrupt output.
- Counter handling explicitly byte-swaps for little-endian kernels; endian mistakes would only show up under CTR/XTS interoperability tests.
- This code assumes SIMD context has been acquired; misuse outside `scoped_ksimd()` would corrupt kernel state.

## Test/Build Signals
- Built as part of the arm64 AES NEON bit-sliced implementation and gated at runtime by the glue module's `ASIMD` feature check.
- Public symbols line up with declarations in `aes-neonbs-glue.c`, so assembler/C ABI mismatches would surface at link time.
- Runtime confidence primarily comes from the kernel crypto API self-tests for `ecb(aes)`, `cbc(aes)`, `ctr(aes)`, and `xts(aes)`.
