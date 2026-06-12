# Research: sources/linux/drivers/crypto/qce/aead.c

## Purpose
Implements QCE AEAD support for authenc(HMAC+CBC) and AES-CCM/RFC4309-CCM. It handles AEAD-specific SG shaping, CCM associated-data formatting, nonce construction, tag extraction/verification, and fallback decisions.

## Important APIs/Data Structures
- Buffer-building helpers:
  - `qce_aead_prepare_dst_buf()`
  - `qce_aead_prepare_buf()`
  - `qce_aead_ccm_prepare_buf()`
  - `qce_aead_ccm_prepare_buf_assoclen()`
  - `qce_aead_prepare_result_buf()`
  - `qce_aead_prepare_ccm_result_buf()`
- CCM helpers:
  - `qce_aead_create_ccm_nonce()`
- Async execution:
  - `qce_aead_async_req_handle()`
  - `qce_aead_done()`
  - `qce_aead_crypt()`
- Key/lifecycle:
  - `qce_aead_ccm_setkey()`
  - `qce_aead_setkey()`
  - `qce_aead_setauthsize()`
  - `qce_aead_init()`
  - `qce_aead_exit()`
- Registration via `aead_def[]`, `qce_aead_register_one()`, and `qce_aead_register()`.

## Control Flow
- AEAD encrypt/decrypt entry points funnel into `qce_aead_crypt()`, which derives `rctx->cryptlen`, validates mode-specific rules, and either triggers fallback or enqueues hardware work.
- `qce_aead_async_req_handle()` normalizes IV handling, especially RFC4309 salt+IV packing, computes effective assoclen, creates a CCM nonce if needed, and builds synthetic SG lists:
  - authenc uses mostly direct SGs plus an appended result dump;
  - CCM may allocate a padded AAD buffer and synthetic source/destination tables.
- After DMA mapping and `qce_dma_prep_sgs()`, `qce_start()` programs the hardware.
- `qce_aead_done()` tears down DMA, frees SG tables, checks status, then:
  - appends produced tags to dst for encrypt;
  - verifies MAC for non-CCM decrypt;
  - uses the CCM temporary result buffer when necessary.
- Completion is reported through the shared QCE core callback.

## Dependencies
- Uses Linux AEAD internals, authenc key parsing, GCM/CCM helper headers, scatterwalk, and shared QCE DMA/common/core code.
- Always allocates a software fallback AEAD transform because several key sizes or shape constraints require it.

## Integration Points
- Registers authenc(HMAC-SHA1/HMAC-SHA256 with DES/3DES/AES-CBC), `ccm(aes)`, and `rfc4309(ccm(aes))`.
- Relies on `common.c` for the actual hardware register programming of auth and cipher segments.
- Shares QCE result-dump semantics with other families but adds AEAD-specific tag extraction and verification logic.

## Risks
- CCM SG shaping is complex: assoc data may be copied into a padded synthetic buffer, and in-place decrypt has special exceptions, making memory-management paths easy to get wrong.
- `need_fallback` is a context-level flag set during key setup or request analysis; if future changes fail to clear it, later requests could be misrouted.
- Tag handling differs between CCM and authenc modes, so using the wrong result path would produce false authentication results.

## Test/Build Signals
- Successful registration of all AEAD definitions is the primary integration signal.
- Important behavioral checks include zero-length request handling, RFC4309 assoclen validation, CCM AAD formatting, and MAC failure surfacing as `-EBADMSG`.
