# Research: sources/linux/drivers/crypto/ccree/cc_aead.c

## Purpose
This file implements the CryptoCell AEAD front-end for Linux `aead` algorithms. It owns AEAD context setup, key preparation, descriptor construction, request submission, completion handling, and algorithm registration for HMAC/XCBC authenc modes plus AES-CCM and AES-GCM variants.

## Important APIs/Data Structures
- `struct cc_aead_handle`: per-driver AEAD state with an SRAM workspace and a list of registered AEAD algorithms.
- `struct cc_aead_ctx`: per-transform state storing driver pointer, encryption key buffer, auth material, selected cipher/hash modes, and negotiated auth/tag sizes.
- `struct aead_req_ctx` from `cc_aead.h`: per-request DMA/mapping state consumed heavily here.
- `cc_aead_init()` / `cc_aead_exit()`: allocate and free DMA-coherent key/auth buffers for a transform.
- `cc_aead_setkey()`: parses authenc keys, handles RFC3686/RFC4309/RFC4106/RFC4543 nonce extraction, validates sizes, and pushes HMAC/XCBC setup descriptors.
- `cc_proc_aead()`: central request path for encrypt/decrypt, including validation, IV shaping, CCM/GCM context preparation, DMA mapping, descriptor assembly, and async submission.
- `cc_aead_complete()`: unmaps DMA, restores the original IV pointer, verifies decrypt tags in software, and zeroes decrypted output on authentication failure.
- `cc_aead_alloc()` / `cc_aead_free()`: register and unregister the AEAD algorithm table.

## Control Flow
- Transform creation enters `cc_aead_init()`, which copies algorithm mode metadata from `struct cc_crypto_alg`, sizes the request context, and allocates coherent buffers for encryption keys plus HMAC or XCBC state as needed.
- `cc_aead_setkey()` splits auth and cipher keys for authenc algorithms via `crypto_authenc_extractkeys()`. CTR-based and RFC wrapper modes peel nonces out of the user key before validation.
- HMAC keys longer than the hash block size are normalized through `cc_get_plain_hmac_key()`, which hashes the key in hardware and writes the padded result back into a DMA buffer.
- Per-request entry points (`cc_aead_encrypt()`, `cc_aead_decrypt()`, and RFC-specific wrappers) zero the request context, save the original IV pointer, adjust associated-data lengths for RFC layouts, optionally rewrite `req->iv`, and call `cc_proc_aead()`.
- `cc_proc_aead()` validates payload geometry, derives CTR/CCM/GCM IV material, builds CCM/GCM auxiliary blocks, maps all buffers through `cc_map_aead_request()`, optionally copies MLLI tables into SRAM, emits the descriptor sequence for the selected auth/cipher mode, and submits through `cc_send_request()`.
- Async completion returns through `cc_aead_complete()`. For decrypt, it compares the produced MAC against the input ICV and returns `-EBADMSG` on mismatch after zeroing plaintext. For fragmented encrypt ICVs, it copies the generated tag back into the destination scatterlist.
- Driver bring-up calls `cc_aead_alloc()`, which allocates SRAM workspace and registers the static `aead_algs[]` templates that match the hardware revision and standards body.

## Dependencies
- Depends on `cc_driver.h` types such as `struct cc_drvdata`, `struct cc_crypto_alg`, mode enums, SRAM addresses, and queue helper macros.
- Uses `cc_buffer_mgr.h` for AEAD DMA mapping/unmapping and scatterlist tag copyback.
- Uses request-manager entry points from `cc_request_mgr.h` (`cc_send_request()`, `cc_send_sync_request()`).
- Uses hash/SRAM helper APIs declared in `cc_hash.h` and `cc_sram_mgr.h` for larval digest state, digest length tables, and workspace allocation.
- Relies on Linux crypto core types from `<crypto/internal/aead.h>`, `<crypto/authenc.h>`, `<crypto/gcm.h>`, and DES helpers.

## Integration Points
- Registers named kernel algorithms including `authenc(hmac(sha1),cbc(aes))`, `ccm(aes)`, `gcm(aes)`, `rfc4309(ccm(aes))`, `rfc4106(gcm(aes))`, and `rfc4543(gcm(aes))`.
- Shares the global algorithm lifecycle with `cc_driver.c`, which allocates AEAD support after hash and cipher subsystems.
- Consumes buffer-manager MLLI layout decisions; single-pass versus double-pass behavior depends on request geometry and alignment computed here and in `cc_buffer_mgr.c`.
- Uses `drvdata->aead_handle->sram_workspace_addr` as temporary SRAM for HMAC scheme processing.

## Risks
- Tag verification is partly software-driven on completion; mismatch handling depends on correct `mac_buf`/`icv_virt_addr` setup and fragmented ICV bookkeeping.
- Several mode-specific IV rewrites temporarily replace `req->iv`; any missed restore path would leak mutated IV state to callers.
- Single-pass versus double-pass selection is sensitive to alignment and special-case mode rules. Incorrect `assoclen` or `cryptlen` handling can produce wrong descriptor flows.
- CCM/GCM auxiliary block formatting is manual and easy to regress, especially RFC4309/RFC4106/RFC4543 associated-data conventions.
- HMAC/XCBC setup uses fixed-size coherent buffers and hardware descriptor sequences; mistakes in key-size validation or padding logic would be security relevant.

## Test/Build Signals
- Build-time signal: algorithm availability is gated by hardware revision and `std_body` checks in `cc_aead_alloc()`.
- Runtime signal: extensive `dev_dbg()` tracing documents context init, key setup, mode selection, and error paths.
- Failure signal: decrypt authentication mismatch returns `-EBADMSG` and zeroes plaintext via `sg_zero_buffer()`.
- Registration signal: successful bring-up logs registered `cra_driver_name` values from `cc_aead_alloc()`.

