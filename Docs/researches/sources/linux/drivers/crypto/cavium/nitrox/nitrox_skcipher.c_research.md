# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_skcipher.c

## Purpose
This file exposes Nitrox symmetric ciphers to the kernel crypto API. It binds Linux `skcipher` transforms to Nitrox flexible-crypto contexts, builds per-request IV and SG layouts, submits requests through the SE request manager, and registers AES/3DES algorithm variants.

## Important APIs/Data Structures
- `struct nitrox_cipher` and `flexi_cipher_table`: map Linux algorithm names to Nitrox firmware cipher IDs.
- Transform lifecycle: `nitrox_skcipher_init`, `nitrox_cbc_init`, `nitrox_skcipher_exit`.
- Key setup: `nitrox_skcipher_setkey`, `nitrox_aes_setkey`, `nitrox_3des_setkey`, `nitrox_aes_xts_setkey`, `nitrox_aes_ctr_rfc3686_setkey`.
- Request helpers: `alloc_src_sglist`, `alloc_dst_sglist`, `nitrox_skcipher_crypt`, `nitrox_cbc_decrypt`.
- Completion callbacks: `nitrox_skcipher_callback`, `nitrox_cbc_cipher_callback`.
- Registration table: `nitrox_skciphers[]`, plus `nitrox_register_skciphers` and `nitrox_unregister_skciphers`.

## Control Flow
Transform initialization acquires the first ready Nitrox device, allocates a DMA-backed hardware crypto context, installs a completion callback, and enlarges request context space to include `struct nitrox_kcrypt_request`. CBC modes use a specialized completion path so the next IV can be restored correctly for in-place and out-of-place operations.

Key setup writes firmware-specific flags and key material into `struct flexi_crypto_context`. Special cases handle AES-XTS by splitting KEY1/KEY2 and RFC3686 CTR by carving the nonce from the tail of the supplied key.

`nitrox_skcipher_crypt` builds a `struct se_crypto_request`, sets opcode `FLEXI_CRYPTO_ENCRYPT_HMAC`, fills general-purpose header fields for crypt length and IV offset, points at the preallocated context handle, constructs source/destination SG buffers with prepended IV and appended ORH/completion words, and hands the request to `nitrox_process_se_request`.

On completion, `nitrox_skcipher_callback` frees the temporary SG buffers and completes the kernel crypto request. `nitrox_cbc_cipher_callback` also updates `req->iv` from the last ciphertext block or the saved source tail, which is necessary for chaining semantics.

## Dependencies
- Linux crypto API, scatterwalk, CTR helper, DES key verifier, and XTS verifier.
- Nitrox context/device interfaces from `nitrox_dev.h`, `nitrox_common.h`, and `nitrox_req.h`.

## Integration Points
- Relies on `nitrox_get_first_device` and Nitrox context alloc/free helpers to bind transforms to hardware.
- Submits through `nitrox_process_se_request` in the request manager.
- Supplies `nitrox_register_skciphers`/`nitrox_unregister_skciphers` to the Nitrox crypto registration layer.

## Risks
- Device selection is static at transform init time; transforms do not migrate if the chosen device later disappears.
- The implementation allocates per-request SG metadata and sometimes copies trailing IV material for in-place CBC decrypt, so memory pressure can surface as request failures.
- Unsupported algorithm names fall through `flexi_cipher_type` and cause runtime `-EINVAL`.
- All requests use the same major opcode with minor `ENCRYPT`/`DECRYPT`; correctness depends on context flags being filled exactly right.

## Test/Build Signals
- Build signals: `crypto_register_skciphers` registration and multiple algorithm descriptors with async/allocation flags.
- Runtime signals: ratelimited `"request failed status"` logging from the completion callback and correct IV chaining after CBC encrypt/decrypt.
- Validation targets include CBC in-place decrypt, RFC3686 CTR key parsing, XTS key split handling, and rejection of invalid AES/3DES keys.
