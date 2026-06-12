# Research: sources/linux/drivers/crypto/chelsio/chcr_algo.c

## Purpose
This is the main algorithm implementation file for the Chelsio CHCR offload driver. It translates Linux crypto API requests into Chelsio firmware work requests for skcipher, ahash/HMAC, and AEAD modes, manages fallback to software implementations when hardware constraints are not met, and handles completion paths from firmware responses.

## Important APIs/Data Structures
- `struct chcr_context`: per-transform driver context holding the selected CHCR device and queue topology.
- `struct ablk_ctx`, `struct chcr_aead_ctx`, `struct hmac_ctx`: per-algorithm private state for skcipher, AEAD, and HMAC/hash handling.
- `struct chcr_skcipher_req_ctx`, `struct chcr_ahash_req_ctx`, `struct chcr_aead_reqctx`: per-request state tracking DMA mappings, progress, IV state, and response continuation.
- `struct chcr_wr`: firmware work request layout containing `fw_crypto_lookaside_wr`, ULP TX headers, security CPL, and key context.
- `create_wreq()`: fills common Chelsio work request metadata including queue IDs, cookie, and ULP headers.
- `create_cipher_wr()`, `create_hash_wr()`, `create_authenc_wr()`, `create_aead_ccm_wr()`, `create_gcm_wr()`: mode-specific work request builders.
- `chcr_handle_resp()`: top-level completion dispatcher that routes responses to cipher, AEAD, or ahash handlers.
- Setkey/authsize entry points: `chcr_aes_cbc_setkey()`, `chcr_aes_ctr_setkey()`, `chcr_aes_rfc3686_setkey()`, `chcr_aes_xts_setkey()`, `chcr_gcm_setkey()`, `chcr_authenc_setkey()`, `chcr_aead_ccm_setkey()`, `chcr_aead_rfc4309_setkey()`, and authsize helpers.
- Algorithm table `driver_algs[]`: declares registered skcipher, ahash/HMAC, GCM, CCM, RFC4106/RFC4309, and authenc variants.

## Control Flow
- Transform initialization allocates software fallback objects and binds the transform to a CHCR device via `chcr_device_init()`.
- Setkey paths precompute hardware key context fields, AES decrypt round keys, HMAC ipad/opad state, GHASH subkey `H`, or CCM salt/nonce state.
- Request entry points (`chcr_aes_encrypt()`, `chcr_aes_decrypt()`, `chcr_ahash_*()`, `chcr_aead_encrypt()`, `chcr_aead_decrypt()`) choose queue indices from the current CPU, increment inflight accounting, and reject full queues unless backlog is allowed.
- DMA mapping helpers map scatterlists and scratch buffers, then WR builders encode IV/AAD/data layout into Chelsio transmit and receive descriptor lists.
- Cipher and hash requests may span multiple work requests. Response handlers update IV/tweak/hash state, continue with additional WRs if data remains, and only complete the Linux request after the final response.
- AEAD requests may switch to software fallback if AAD size, DSGL size, zero-length payload, or WR size exceed hardware expectations.
- Completion handlers unmap DMA, optionally verify authentication tags in software, decrement inflight counts, and invoke the Linux crypto completion callback.
- `start_crypto()` and `stop_crypto()` register and unregister the algorithms exposed through `driver_algs[]`.

## Dependencies
- Depends on `chcr_core.h`, `chcr_algo.h`, and `chcr_crypto.h` for device selection, protocol macros, context definitions, and helper declarations.
- Uses Chelsio transport/firmware headers such as `t4fw_api.h` and `t4_msg.h` for work request and CPL formats.
- Uses Linux crypto internals for skcipher, ahash, AEAD, GCM, CCM, HMAC/authenc, CTR, scatterwalk, and fallback allocation.
- Relies on DMA mapping, SKB construction, scatterlist walking, and the cxgb4 transport send path via `chcr_send_wr()`.

## Integration Points
- Registers Linux crypto algorithms including `cbc(aes)`, `xts(aes)`, `ctr(aes)`, `rfc3686(ctr(aes))`, `sha{1,224,256,384,512}`, `hmac(sha*)`, `gcm(aes)`, `rfc4106(gcm(aes))`, `ccm(aes)`, `rfc4309(ccm(aes))`, and multiple `authenc(...)` combinations.
- Completes requests using response packets delivered by `chcr_core.c` through `chcr_handle_resp()`.
- Shares DMA helpers and request context layout with the rest of the CHCR driver stack; this file is where most hardware/software boundary decisions are made.
- Uses software fallbacks as first-class integration points, not just error handling, for unsupported sizes, unsupported layouts, and verification modes requiring software tag comparison.

## Risks
- The file is large and multiplexes many protocol variants, so subtle bugs in one shared helper can affect unrelated modes.
- Multipart cipher and hash flows rely on careful maintenance of `processed`, SG offsets, IV/tweak state, and queue cookies; continuation mistakes would corrupt data or deadlock completion.
- Fallback decisions are partly based on WR sizing and scatterlist shapes. Incorrect sizing arithmetic can lead to malformed firmware requests or silent software fallback behavior changes.
- AEAD verification mixes hardware and software tag validation depending on auth size; mismatched policy here could introduce acceptance/rejection differences.
- Device detach safety depends on accurate inflight accounting through `chcr_inc_wrcount()`/`chcr_dec_wrcount()`.

## Test/Build Signals
- Build signal: this file must compile against Chelsio cxgb4 headers, Linux crypto internals, and DMA/SKB APIs; registration code exercises all algorithm table entries at module startup.
- Runtime signal: successful operation requires `start_crypto()` to register algorithms and firmware responses to reach `chcr_handle_resp()`.
- Error counters are updated in the underlying adapter statistics for cipher, digest, AEAD, fallback, completion, and error events, which gives a runtime health signal even though this file contains no self-tests.
