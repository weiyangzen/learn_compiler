# Research: sources/linux/drivers/crypto/amcc/crypto4xx_alg.c

## Purpose
Implements the algorithm-facing side of the PPC4xx accelerator: SA command construction, AES skcipher setkey/encrypt/decrypt operations, CTR/RFC3686 quirks, AEAD CCM/GCM setup, and software fallback setup for hardware edge cases.

## Important APIs/Data Structures
- `set_dynamic_sa_command_0()` and `set_dynamic_sa_command_1()`: fill the hardware Security Association command words.
- `crypto4xx_setkey_aes*()`: allocate and populate inbound/outbound SA templates for ECB/CBC/CTR/RFC3686.
- `crypto4xx_ctr_crypt()`: detects 32-bit counter overflow and falls back to software because hardware increments only the low 32 bits.
- `crypto4xx_setkey_aes_ccm()` / `crypto4xx_setkey_aes_gcm()`: prepare AEAD SAs including digest configuration and GCM hash subkey generation.
- `crypto4xx_aead_need_fallback()`: rejects hardware-incompatible AEAD parameters such as odd authsize, small payloads, or invalid CCM L values.

## Control Flow
Setkey functions allocate SA memory via `crypto4xx_alloc_sa()`, populate command fields and key material, and clone inbound templates into outbound variants with direction/opcode adjustments. Encrypt/decrypt entry points are generally thin wrappers around `crypto4xx_build_pd()` from the core file. CTR mode first checks whether the whole-IV counter semantics expected by Linux tests would overflow the hardware's low-32-bit-only counter and, if so, executes a synchronous software fallback. AEAD request paths optionally fallback, otherwise build a temporary SA view with request-specific digest length and IV formatting before handing the job to the descriptor builder.

## Dependencies
Depends on the register and SA layout headers plus the descriptor-building service in `crypto4xx_core.c`. Uses Crypto API skcipher/aead interfaces, AES helper code for GCM hash-key derivation, and software fallback transforms stored in `struct crypto4xx_ctx`.

## Integration Points
- Called by the algorithm registry stored in `crypto4xx_core.c`.
- Consumes SA field-offset helpers/macros from `crypto4xx_sa.h`.
- Uses `crypto4xx_build_pd()` as the handoff point from Crypto API request objects to hardware descriptor rings.

## Risks
The file encodes hardware behavior assumptions directly into fallback rules, especially for CTR and AEAD constraints; removing those guards would reintroduce semantic bugs rather than obvious crashes. SA command construction is bitfield-heavy, so errors can produce valid-looking but incorrect hardware operations. GCM relies on software AES to derive the GHASH key, so mismatch between that derivation and hardware expectations would break authentication silently.

## Test/Build Signals
Good coverage comes from algorithm selftests for ECB/CBC/CTR/RFC3686/CCM/GCM, especially the Linux vectors that exercise CTR overflow behavior and odd AEAD parameter combinations. Build-time linkage depends on the prototypes in `crypto4xx_core.h` and the algorithm array in the core file. Fallback paths are explicit and should be hit in targeted tests rather than treated as failures by default.
