# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-aead.c

## Purpose
- Implements the EIP93 AEAD frontend for Linux Crypto API `aead` transforms, covering authenc combinations that pair HMAC-MD5/SHA1/SHA224/SHA256 with CBC or RFC3686 CTR ciphers.
- Bridges Crypto API AEAD requests onto the shared EIP93 descriptor/DMA pipeline by translating keys, AAD metadata, IV state, and completion handling into the `eip93-common.c` request machinery.

## Important APIs/Data Structures
- `eip93_aead_handle_result()` is the completion callback dispatched from the driver core; it unmaps DMA, restores IV/state through `eip93_handle_result()`, and completes the `aead_request`.
- `eip93_aead_setkey()` parses combined authenc keys with `crypto_authenc_extractkeys()`, validates cipher-specific key material, fills the hardware `sa_record`, stores the RFC3686 nonce when needed, and precomputes HMAC digests through `eip93_hmac_setkey()`.
- `eip93_aead_setauthsize()` and `eip93_aead_setassoc()` update `struct sa_record` command words so the hardware knows the digest size and AAD/hash offset.
- `eip93_aead_crypt()` populates `struct eip93_cipher_reqctx` with text length, auth size, AAD length, scatterlists, IV size, descriptor flags, and DMA address of the security association record.
- The file instantiates many `struct eip93_alg_template` objects that the platform driver later registers as Crypto API AEAD algorithms.

## Control Flow
- Transform creation enters `eip93_aead_cra_init()`, which sizes the per-request context, binds the template's `eip93` pointer and flags into `struct eip93_crypto_ctx`, and allocates a persistent `sa_record`.
- `setkey` validates and classifies the authenc key, configures the SA for encrypt+hash outbound processing, copies the cipher key into the SA, and precomputes HMAC inner/outer digest state.
- `encrypt` and `decrypt` both stamp request flags into `eip93_cipher_reqctx`; decrypt additionally flips inbound direction bits and disables digest/pad copying so the engine verifies rather than appends the tag.
- On first use after key or AAD-size changes, `eip93_aead_setassoc()` writes the AAD offset into the SA; later requests reject mismatched `assoclen` values instead of rebuilding per-request.
- `eip93_aead_crypt()` DMA-maps the SA record, adjusts `textsize` for decrypt requests to exclude the incoming authentication tag, and hands the request to `eip93_send_req()` through `eip93_aead_send_req()`.

## Dependencies
- Depends on Linux Crypto API AEAD helpers from `<crypto/aead.h>`, authenc key parsing from `<crypto/authenc.h>`, AES and DES key validators, and DMA mapping helpers.
- Relies on shared EIP93 logic from `eip93-cipher.h`, `eip93-common.h`, and `eip93-regs.h` for request validation, descriptor emission, SA layout, and result handling.
- Uses `struct eip93_crypto_ctx`, `struct eip93_cipher_reqctx`, and `struct sa_record` contracts defined in the EIP93 headers.

## Integration Points
- Registered by `eip93-main.c` through the global `eip93_algs[]` table when the hardware advertises the required AES/DES/hash capabilities.
- Reuses the same descriptor ring path as symmetric cipher requests, so AEAD traffic shares `eip93_send_req()`, `check_valid_request()`, `eip93_unmap_dma()`, and the result-descriptor interrupt path.
- HMAC precomputation delegates to the EIP93 hash algorithms by calling `eip93_hmac_setkey()`, which allocates a software `ahash` transform named `sha*-eip93` or `md5-eip93`.

## Risks
- `ctx->set_assoc` caches one AAD length in the SA record and later rejects different lengths, so callers that vary `assoclen` across requests on the same transform will see hard failures instead of transparent reprogramming.
- `eip93_aead_cra_exit()` always unmaps `ctx->sa_record_base`, but that DMA address is assigned per request in `eip93_aead_crypt()`, so teardown correctness depends on no stale or unmapped value surviving transform lifetime.
- The file hardcodes outbound encrypt+hash opcode setup in `setkey` and then mutates bits for decrypt paths later, which makes request-direction state partially persistent in `sa_record`.
- RFC3686 handling strips the nonce from the tail of the encryption key and stores it in both context and SA state; malformed combined keys fail late if lengths are inconsistent.

## Test/Build Signals
- Every algorithm template advertises `CRYPTO_ALG_ASYNC`, `CRYPTO_ALG_KERN_DRIVER_ONLY`, and `CRYPTO_ALG_ALLOCATES_MEMORY`, which signals asynchronous hardware-backed registration rather than pure software fallback.
- Build-time coupling is visible through direct includes of `eip93-aead.h`, `eip93-cipher.h`, `eip93-common.h`, and `eip93-regs.h`; this file is not standalone.
- Runtime success is observable through successful `crypto_register_aead()` calls in `eip93-main.c` and through request completion paths that call `aead_request_complete()`.
