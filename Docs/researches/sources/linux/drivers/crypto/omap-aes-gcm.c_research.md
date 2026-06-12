# Research: sources/linux/drivers/crypto/omap-aes-gcm.c

## Purpose
Implements OMAP hardware-accelerated AES-GCM and RFC4106 GCM request handling on top of the shared OMAP AES engine and DMA infrastructure.

## Important APIs/Data Structures
- `omap_aes_gcm_copy_buffers()`: prepares aligned scatterlists for associated data, payload, and destination handling.
- `omap_aes_gcm_prepare_req()`: binds the AEAD request to the device, copies aligned buffers, and programs hardware control state.
- `omap_aes_gcm_crypt()`: common entry path for GCM encrypt/decrypt and RFC4106 variants.
- `omap_aes_gcm_dma_out_callback()` and `omap_aes_gcm_done_task()`: post-DMA tag extraction, verification, cleanup, and request finalization.
- `omap_aes_gcm_setkey()` / `omap_aes_4106gcm_setkey()`: store hardware key material and software AES key schedule used for IV pre-encryption.

## Control Flow
- Public encrypt/decrypt entry points assemble the IV format, precompute the initial authentication mask with `do_encrypt_iv()`, and short-circuit the empty-data case by writing the tag directly.
- Requests are queued onto the crypto engine via `omap_aes_gcm_handle_queue()`.
- `omap_aes_gcm_crypt_req()` prepares the request and either starts DMA or, for zero data length after buffer setup, directly invokes the DMA completion callback.
- The DMA completion path XORs hardware tag registers with the precomputed/authenticated tag state, copies tags to output on encrypt, verifies zeroed result bytes on decrypt, cleans bounce buffers, and finalizes the AEAD request.

## Dependencies
- Shared device/runtime helpers from `omap-aes.c` and `omap-crypto.h`.
- Linux crypto engine, GCM helpers, DMA mapping, scatterwalk, and PM runtime.

## Integration Points
- Registered as AEAD algorithms by `omap-aes.c` for OMAP4-class hardware data tables.
- Uses `struct omap_aes_reqctx` and `struct omap_aes_gcm_ctx` defined in shared OMAP headers.

## Risks
- Buffer alignment/copy logic is complex because AAD and ciphertext may share or alias scatterlists.
- Decrypt authenticity check relies on the post-XOR tag buffer becoming all zero bytes; regressions here would cause false accepts or rejects.
- RFC4106 handling subtracts 8 bytes from `assoclen`, so malformed request metadata can break layout assumptions.

## Test/Build Signals
- Built into the OMAP AES driver and registered through crypto engine AEAD registration.
- Strong runtime signals are correct GCM tag generation/verification, zero-length message behavior, and RFC4106 nonce handling.
