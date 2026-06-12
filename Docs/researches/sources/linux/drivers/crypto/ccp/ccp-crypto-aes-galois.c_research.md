# Research: sources/linux/drivers/crypto/ccp/ccp-crypto-aes-galois.c

## Purpose
This file exposes AES-GCM as a CCP-backed AEAD algorithm for version 5 hardware. It validates keys and tag sizes, formats the IV/counter block expected by the engine, and registers `gcm(aes)` with the kernel crypto API.

## Important APIs/Data Structures
- Request lifecycle: `ccp_aes_gcm_setkey`, `ccp_aes_gcm_setauthsize`, `ccp_aes_gcm_crypt`, `ccp_aes_gcm_encrypt`, `ccp_aes_gcm_decrypt`.
- Transform lifecycle: `ccp_aes_gcm_cra_init`, `ccp_aes_gcm_cra_exit`.
- Registration helpers: `struct ccp_aes_aead_def`, `ccp_register_aes_aead`, `ccp_register_aes_aeads`.
- Uses `struct ccp_ctx` and `struct ccp_aes_req_ctx` from `ccp-crypto.h`.

## Control Flow
Key setup validates AES key size and records mode `CCP_AES_MODE_GCM` plus the key scatterlist. `ccp_aes_gcm_setauthsize` accepts the standard GCM tag lengths supported by the crypto API.

`ccp_aes_gcm_crypt` rejects uninitialized keys, wrong modes, or missing IVs. It expands the user IV into a 16-byte counter block by copying the 12-byte IV, zeroing the next three bytes, and setting the last byte to `1`. It then fills a CCP AES command where `src` contains AAD concatenated with plaintext/ciphertext, `src_len` is `cryptlen`, `aad_len` is `assoclen`, `dst` holds ciphertext plus tag, and `authsize` comes from the AEAD transform. Submission is delegated to `ccp_crypto_enqueue_request`.

Registration is version-gated so `gcm(aes)` is only offered when `ccp_version() >= 5.0`.

## Dependencies
- Linux AEAD API, GCM constants, AES helpers, and generic crypto support.
- Shared CCP queueing/context definitions from `ccp-crypto.h`.

## Integration Points
- Added to the AEAD algorithm list in `ccp-crypto-main.c`.
- Runs on top of the generic CCP AES engine rather than a separate GCM-specific queueing path.
- Shares request-context sizing and completion plumbing with other CCP crypto algorithms.

## Risks
- The code assumes the source buffer already concatenates AAD and payload in the hardware-expected layout; misuse by callers or changes in the API contract would break authentication.
- The transform advertises fallback-required flags but this file itself contains no software fallback path.
- Only version 5 devices expose the algorithm, which can create configuration-dependent availability differences.

## Test/Build Signals
- Build signals: registers one `aead_alg` with `cra_name` `gcm(aes)` when supported hardware exists.
- Runtime signals: failure to set a valid authsize or key length returns `-EINVAL` early.
- Validation should cover encrypt/decrypt with different auth sizes, nonzero AAD, and version gating on v3 vs v5 hardware.
