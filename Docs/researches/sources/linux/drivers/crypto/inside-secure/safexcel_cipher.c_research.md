# Research: sources/linux/drivers/crypto/inside-secure/safexcel_cipher.c

## Purpose
This file is the Safexcel symmetric-crypto implementation layer for the Inside Secure/Marvell EIP97/EIP197 engine. It translates Linux Crypto API `skcipher` and `aead` requests into Safexcel command/result descriptors, context records, and token streams, then registers a large set of hardware-backed cipher and AEAD algorithms.

## Important APIs/data structures
- `struct safexcel_cipher_ctx` stores the persistent transform state: hardware context base, algorithm/mode selection, AEAD/XCM flags, IV behavior, key material, nonce/counter setup, hash algorithm selection, state size, and optional software fallback AEAD.
- `struct safexcel_cipher_req` stores per-request execution state: encrypt/decrypt direction, expected result descriptor count, cache-invalidation requirement, and mapped scatterlist counts.
- `safexcel_skcipher_iv()`, `safexcel_skcipher_token()`, `safexcel_aead_iv()`, and `safexcel_aead_token()` encode the hardware token/control stream for plain cipher and AEAD operations.
- `safexcel_context_control()` builds the command descriptor control words that bind key length, cipher/hash algorithm, encrypt/decrypt direction, and special HMAC/XCM handling.
- `safexcel_send_req()` is the main request-to-descriptor translation function for both skcipher and AEAD requests.
- `safexcel_queue_req()`, `safexcel_skcipher_send()`, `safexcel_aead_send()`, `safexcel_skcipher_handle_result()`, and `safexcel_aead_handle_result()` connect this file to the driver’s async queue/worker framework.
- Numerous `struct safexcel_alg_template` instances expose algorithms such as AES/DES/3DES/SM4/ChaCha20 skciphers, authenc variants, GCM/CCM, RFC4106/RFC4543/RFC4309 IPsec forms, XTS, and ChaCha20-Poly1305.

## Control flow
- Transform initialization starts in `safexcel_skcipher_cra_init()` or `safexcel_aead_cra_init()`, which bind the per-transform send/result callbacks and initialize default IV/counter behavior.
- Setkey paths validate keys, pre-expand AES keys when needed, extract RFC3686 nonces or AEAD auth/encryption subkeys, compute HMAC ipad/opad state via `safexcel_hmac_setkey()`, and mark cached hardware contexts invalid when state changes.
- Request submission enters `safexcel_encrypt()`, `safexcel_decrypt()`, `safexcel_aead_encrypt()`, or `safexcel_aead_decrypt()`, which queue a `safexcel_cipher_req` through `safexcel_queue_req()`.
- When the worker drains the queue, `safexcel_skcipher_send()` or `safexcel_aead_send()` either sends a cache-invalidation command or calls `safexcel_send_req()`.
- `safexcel_send_req()` maps source/destination scatterlists for DMA, copies keys/HMAC state into the context record, emits one or more command descriptors, emits result descriptors, and records the request against the first result descriptor.
- Completion paths consume result descriptors, check hardware error tokens, unmap DMA, update CBC IVs when required, and either complete the request or requeue after context invalidation.
- Transform exit zeroes key/context material and either frees the context record directly or submits an explicit invalidation request before freeing it.

## Dependencies
- Linux crypto interfaces: `<crypto/aead.h>`, `<crypto/skcipher.h>`, `<crypto/internal/aead.h>`, `<crypto/internal/skcipher.h>`, AES/DES/SM4/ChaCha/Poly1305/GCM/GHASH/XTS helpers, and authenc helpers.
- DMA and scatterlist infrastructure from the kernel DMA API.
- Shared Safexcel core definitions from `"safexcel.h"`: descriptor formats, context structures, algorithm masks, cache invalidation helpers, per-ring queues, and request bookkeeping.
- The ahash implementation indirectly, because AEAD HMAC setup depends on `safexcel_hmac_setkey()` from the hash side.

## Integration points
- Registers many Crypto API algorithms through `struct safexcel_alg_template`, so higher layers select these implementations by standard algorithm names like `cbc(aes)`, `gcm(aes)`, `rfc4106(gcm(aes))`, or `chacha20`.
- Uses the shared Safexcel ring worker model by filling `ctx->base.send` and `ctx->base.handle_result`.
- Shares hardware context cache invalidation logic with the broader driver through `ctx->base.needs_inv`, `safexcel_invalidate_cache()`, and per-ring queues/workqueues.
- Falls back to software AEAD implementations for some combinations, especially ChaCha20-Poly1305 and SM4+SM3 cases where the hardware path is incomplete or wrapped.

## Risks
- The file contains many algorithm/mode-specific branches; IV layout, digest placement, or token sequencing bugs can be isolated to particular combinations rather than fail uniformly.
- Zero-length handling is hardware-sensitive; the code emits dummy descriptors because EIP97/EIP197 can hang on zero-length command packets.
- Cache invalidation is correctness-critical. Reusing a stale context record after a key/HMAC-state change would cause silent cryptographic corruption.
- AEAD flows alter input/output lengths asymmetrically on encrypt vs decrypt and may skip AAD bytes in result buffers; off-by-one or scatterlist sizing mistakes would surface as DMA or authentication failures.
- Some algorithms rely on software fallback objects, so configuration or fallback allocation failure can turn a nominally accelerated algorithm into an unavailable or partially accelerated one.

## Test/build signals
- Build-time exposure is visible through the large set of `struct safexcel_alg_template` definitions, each naming Crypto API algorithms and driver names.
- Runtime health signals include descriptor error checks in `safexcel_handle_req_result()` and warning/error logging for unsupported keys, algorithms, mapping failures, and invalidation completion failures.
- Support for software fallback paths is a signal that maintainers expect mixed hardware/software execution for some modes.
- There are no direct unit tests in this file; the main confidence signals are successful algorithm registration, correct async completions, and absence of hardware descriptor error reports.
