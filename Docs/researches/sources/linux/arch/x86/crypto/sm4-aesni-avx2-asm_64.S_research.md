# Research: sources/linux/arch/x86/crypto/sm4-aesni-avx2-asm_64.S

## Purpose
This assembly file widens the SM4 AES-NI vector engine to AVX2, providing 16-block CTR and CBC decrypt kernels plus the internal 16-block transform worker.

## Important APIs and Data Structures
- Internal worker: `__sm4_crypt_blk16`.
- Exported symbols:
  - `sm4_aesni_avx2_ctr_enc_blk16`
  - `sm4_aesni_avx2_cbc_dec_blk16`
- Uses YMM register packing, round macros, and shared byte-swap/mask constants.

## Control Flow
- `__sm4_crypt_blk16` performs the core 32-round SM4 transform over sixteen packed blocks.
- The CTR kernel loads the IV, constructs sixteen consecutive counter blocks, branches to a slower carry-aware sequence near overflow, encrypts the counters, XORs them with plaintext, stores output, and writes back the incremented IV.
- The CBC decrypt kernel loads sixteen ciphertext blocks, decrypts them, XORs them with the IV and prior ciphertext stream in packed order, then updates `iv` to the last ciphertext block.

## Dependencies
- AVX2, AVX, and AES-NI instructions.
- Caller-managed round-key arrays and FPU context.
- x86_64 kernel linkage/frame support.

## Integration Points
- Called by `sm4_aesni_avx2_glue.c` through the helper interface in `sm4-avx.h`.
- Extends the AVX design rather than replacing it entirely; the C layer still shares common walk logic with the AVX module.

## Risks
- Counter carry handling for sixteen counters is a prime correctness hotspot.
- Packed CBC XOR sequencing must align exactly with the memory layout expected by the C helper.
- Wider vector width raises the cost of any bug because more blocks are corrupted per invocation.

## Test/Build Signals
- Build validation requires AVX2-enabled assembly and linkage.
- Runtime tests should cover exact 16-block chunks, mixed tails handled in C, and near-overflow CTR IVs.
