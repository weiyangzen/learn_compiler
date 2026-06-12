# Research: sources/linux/lib/crypto/x86/aes-aesni.S

## Purpose
This assembly file implements AES key expansion and single-block encryption/decryption using AES-NI instructions for both x86_64 and i386. It avoids AVX requirements and relies only on AES-NI plus SSE4.1-era vector instructions available on AES-NI CPUs.

## Important APIs/Data Structures
Exported symbols are `aes128_expandkey_aesni()`, `aes256_expandkey_aesni()`, `aes_encrypt_aesni()`, and `aes_decrypt_aesni()`. `.Lmask` supports byte shuffle extraction/rotation of the previous key word, and `.Lrcon` stores AES round constants. Macro helpers `_prefix_sum`, `_gen_round_key`, `_aes_expandkey_aesni`, and `_aes_crypt_aesni` encode the key schedule and round loops.

## Control Flow
Key expansion copies the raw AES-128 or AES-256 key into the round-key buffer, then loops over round constants to generate remaining round keys. AES-256 alternates the normal rotated/SubBytes/rcon step with the no-rcon SubBytes step for the second key in each pair. If inverse round keys are requested, the code reverses the standard round-key order and applies `aesimc` to middle keys. Encryption/decryption load one block, xor the first round key, iterate normal rounds with `aesenc` or `aesdec`, then finish with `aesenclast` or `aesdeclast`.

## Dependencies
The file depends on `<linux/linkage.h>`, x86 calling conventions, XMM registers, AES-NI instructions, `pshufb`, and stack/register handling differences between x86_64 and i386. It assumes the C caller has entered a valid kernel FPU/SIMD context.

## Integration Points
`x86/aes.h` declares these symbols and calls them from architecture hooks after CPU feature and FPU-usability checks. The expanded key layout is explicitly compatible with the generic AES implementation, allowing generic fallback and AES-NI accelerated operation to share storage.

## Risks
The assembly is sensitive to ABI register mappings, especially the i386 `-mregparm=3` path and stack argument for input. AES-192 is intentionally not accelerated here for key expansion. Key-schedule correctness depends on using `aesenclast` as a SubBytes primitive and on correct inverse-key generation.

## Test/Build Signals
Assembler/build failures would expose syntax, register, or linkage problems. Runtime AES known-answer tests should catch key expansion and block encrypt/decrypt errors. FPU misuse would show as kernel context bugs rather than deterministic vector mismatches.
