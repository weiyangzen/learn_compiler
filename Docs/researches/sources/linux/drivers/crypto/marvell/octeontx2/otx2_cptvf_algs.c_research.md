# Research: sources/linux/drivers/crypto/marvell/octeontx2/otx2_cptvf_algs.c

## Purpose
This file is the Linux crypto API frontend for the CPT VF. It translates skcipher and AEAD requests into CPT request-manager structures, manages software fallback ciphers, prepares HMAC/AES-GCM/CBC/XTS contexts, submits asynchronous requests to CPT queues, and registers/unregisters the exposed crypto algorithms.

## Important APIs/data structures
- Device selection and global registration:
  - `get_se_device()`
  - `otx2_cpt_crypto_init()`
  - `otx2_cpt_crypto_exit()`
  - `struct cpt_device_table se_devices`
- Skcipher path:
  - `cpt_enc_dec()`, `otx2_cpt_skcipher_encrypt()`, `otx2_cpt_skcipher_decrypt()`
  - key setup helpers for AES, DES3, and XTS
  - `otx2_cpt_enc_dec_init()` / `otx2_cpt_skcipher_exit()`
- AEAD path:
  - `cpt_aead_enc_dec()`, `otx2_cpt_aead_encrypt()`, `otx2_cpt_aead_decrypt()`
  - null-cipher HMAC path helpers
  - GCM/HMAC/AES context initialization and setkey/authsize routines
  - `otx2_cpt_aead_exit()`
- Completion callbacks:
  - `otx2_cpt_skcipher_callback()`
  - `otx2_cpt_aead_callback()`
  - `output_iv_copyback()`
- Algorithm tables:
  - `otx2_cpt_skciphers[]`
  - `otx2_cpt_aeads[]`

## Control flow
- A request enters through a registered Linux crypto algorithm method.
- The code validates lengths/alignment, zeroes the per-request context, constructs control words and CPT context headers, serializes input/output SG lists into `struct otx2_cpt_req_info`, selects a CPU-local LF via `get_se_device()`, sets the engine group, and calls `otx2_cpt_do_request()`.
- Completion arrives asynchronously through the request manager; callbacks perform final software checks, copy back IV state if needed, destroy DMA-backed instruction info, and complete the Linux crypto request.
- Fallback paths are used when request size or algorithm constraints exceed the driver’s supported fast path.
- Global algorithm registration is reference-counted across devices: algorithms are registered only when the expected device count is reached and removed when the last device exits.

## Dependencies
- Uses Linux crypto APIs for skcipher, AEAD, HMAC, GCM, shash, authenc, cryptd, and scatterlist helpers.
- Depends on `otx2_cptvf.h`, `otx2_cptvf_algs.h`, `otx2_cpt_reqmgr.h`, and `cn10k_cpt.h`.
- Submission and completion depend on VF request-manager code and LF state.

## Integration points
- `otx2_cptvf_main.c` calls `otx2_cpt_crypto_init()` once LFs are ready and `otx2_cpt_crypto_exit()` during shutdown.
- `otx2_cptvf_reqmgr.c` executes the actual queue submission and completion handling behind `otx2_cpt_do_request()`.
- CN10K errata/hardware-context helpers from `cn10k_cpt.h` are used for per-session hardware context management.

## Risks
- Request construction is algorithm-specific and stateful; mistakes in offsets, auth sizes, or key layout can produce silent crypto corruption rather than obvious faults.
- The null-cipher AEAD path relies on software HMAC comparison and special handling for truncated HMAC write-length warnings.
- Global device registration assumes stable `num_devices` expectations; mismatches can leave algorithms unregistered even when a device is present.
- Fallback and hardware paths share request contexts; incorrect reqsize calculations would corrupt embedded fallback request objects.

## Test/build signals
- Build signal: successful registration of `skcipher_alg` and `aead_alg` tables depends on this file compiling and linking.
- Runtime signal: algorithms like `cbc(aes)`, `xts(aes)`, `authenc(hmac(...),cbc(aes))`, and `rfc4106(gcm(aes))` appearing and completing requests correctly validates the path.
- Failure signals include fallback-only behavior, invalid length/alignment rejections, or post-completion HMAC mismatch errors.
