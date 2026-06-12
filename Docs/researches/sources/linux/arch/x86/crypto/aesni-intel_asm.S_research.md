# Research: sources/linux/arch/x86/crypto/aesni-intel_asm.S

## Purpose
This file is the classic AES-NI assembly backend for AES block operations and several block modes. It provides key expansion plus direct implementations of ECB, CBC, CTS-CBC, CTR, and XTS using AES-NI instructions, and serves as the lower-level engine behind the C glue module that registers Linux crypto algorithms.

## Important APIs/Data Structures
- Exported symbols:
  - `aesni_set_key`
  - `aesni_enc`
  - `aesni_ecb_enc`, `aesni_ecb_dec`
  - `aesni_cbc_enc`, `aesni_cbc_dec`
  - `aesni_cts_cbc_enc`, `aesni_cts_cbc_dec`
  - `aesni_ctr_enc` on x86_64
  - `aesni_xts_enc`, `aesni_xts_dec`
- Internal helpers:
  - key expansion fragments `_key_expansion_128`, `_key_expansion_192a`, `_key_expansion_192b`, `_key_expansion_256a`, `_key_expansion_256b`
  - block AES helpers `_aesni_enc1`, `_aesni_enc4`, `_aesni_dec1`, `_aesni_dec4`
  - counter helpers `_aesni_inc_init`, `_aesni_inc`
  - macro `_aesni_gf128mul_x_ble` for XTS tweak multiplication
- Implicit data-structure assumptions:
  - AES key length stored at offset 480 in `struct crypto_aes_ctx`
  - decryption round keys stored 240 bytes after the encryption schedule
  - 16-byte-aligned round keys suitable for `movaps`
- Tables in `.rodata` include the CTS permutation table, byte-swap mask, and GF(2^128) tweak-multiply mask.

## Control Flow
`aesni_set_key` expands the user key for AES-128, AES-192, or AES-256 using `aeskeygenassist` and the small expansion helpers. After generating the encryption schedule, it constructs the decryption schedule by reversing the order and applying `aesimc` to the interior round keys.

Single-block encryption/decryption is handled by `_aesni_enc1` and `_aesni_dec1`, while `_aesni_enc4` and `_aesni_dec4` process four blocks in parallel for better throughput in ECB/CBC/CTR/XTS loops. Public mode functions choose between 4-block and 1-block loops based on the remaining byte count.

ECB is straightforward block iteration. CBC encryption chains through `STATE`, while CBC decryption preserves input ciphertext blocks so each decrypted block can be XORed with the previous ciphertext or IV. CTS-CBC variants special-case the final two blocks using shuffle tables to implement ciphertext stealing semantics.

On x86_64, CTR mode initializes a byte-swapped little-endian counter view, increments it with `_aesni_inc`, AES-encrypts successive counter blocks, and XORs the keystream with plaintext/ciphertext. XTS mode uses `_aesni_gf128mul_x_ble` to update the tweak in GF(2^128), supports 4-block and 1-block loops, and has dedicated ciphertext-stealing tails for non-block-multiple lengths.

## Dependencies
- Includes `linux/linkage.h`, `linux/objtool.h`, and `asm/frame.h`.
- Assumes AES-NI instruction support at module load time.
- Shares the `crypto_aes_ctx` layout with the C glue and with newer AVX/VAES assembly files.
- On x86_64, CTR mode depends on big-endian IV semantics from callers and maintains the incremented IV back to memory.

## Integration Points
- `aesni-intel_glue.c` declares these symbols with `asmlinkage` and wraps them in Linux `skcipher` and `aead` algorithm callbacks.
- `aes_set_key_common()` in the glue code calls `aesni_set_key` inside `kernel_fpu_begin()/end()`.
- Mode wrappers such as `ecb_encrypt`, `cbc_decrypt`, `ctr_crypt_aesni`, and `xts_crypt()` pass scatterwalk-mapped buffers directly to these entry points.
- Newer AVX/VAES files reuse the same C key-setup conventions but do not call into this file directly; integration is at the common glue layer.

## Risks
- Offset 480 for key length and the 240-byte separation between encryption and decryption schedules are baked into the assembly.
- CTS implementations are fragile because they depend on permutation-table addressing and overlap-aware memory sequencing.
- The x86 and x86_64 paths diverge in register allocation and in availability of CTR mode; changes need to preserve both ABIs.
- Mode functions generally expect block-aligned lengths except for the dedicated CTS/CTR behavior the glue layer arranges. Misuse from C would not be self-correcting.
- `movaps`-based loads assume alignment guarantees from key setup and context allocation.

## Test/Build Signals
- Build signals:
  - successful assembly of both x86 and x86_64 conditional paths
  - objtool/frame annotations remaining valid
- Functional signals:
  - matching known-answer vectors for AES-128/192/256 single-block encrypt/decrypt
  - mode tests for ECB, CBC, CTR, CTS-CBC, and XTS
  - XTS tails that are not multiples of 16 bytes
- Integration signal:
  - the glue layer’s setkey and walk-based wrappers should interoperate without alignment faults or IV drift
