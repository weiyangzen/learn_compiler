# Research: sources/linux/drivers/crypto/inside-secure/eip93/eip93-cipher.c

## Purpose
- Implements the EIP93 skcipher frontend for ECB/CBC/CTR/RFC3686 AES plus ECB/CBC DES and 3DES.
- Translates Linux Crypto API skcipher operations into EIP93 SA records and request contexts, then hands those requests to the shared descriptor/DMA path in `eip93-common.c`.

## Important APIs/Data Structures
- `eip93_skcipher_handle_result()` is the skcipher completion callback that unmaps DMA, restores IV state, and completes the `skcipher_request`.
- `eip93_skcipher_setkey()` validates DES/3DES keys or expands AES keys for sanity checking, initializes `struct sa_record` via `eip93_set_sa_record()`, copies raw key material into the SA, and stores RFC3686 nonce state.
- `eip93_skcipher_crypt()` fills `struct eip93_cipher_reqctx` with request metadata and DMA-maps the per-transform SA record.
- The file exports multiple `struct eip93_alg_template` instances, one per cipher/mode combination, each embedding the Crypto API method table and transform metadata.

## Control Flow
- `eip93_skcipher_cra_init()` sizes the request context, zeroes the per-transform context, binds the template's device and type, and allocates a persistent `sa_record`.
- `setkey` inspects algorithm flags from the selected template, parses RFC3686 nonce material when necessary, validates the key, and programs the SA command words and key fields.
- `encrypt` and `decrypt` set per-request direction bits in `eip93_cipher_reqctx`; decrypt additionally marks the SA for inbound processing by setting `EIP93_SA_CMD_DIRECTION_IN`.
- `eip93_skcipher_crypt()` rejects zero-length requests early, enforces block alignment for ECB/CBC, maps the SA record, fills `rctx`, and submits through `eip93_skcipher_send_req()`.
- `eip93_skcipher_send_req()` runs shared validation with `check_valid_request()` and then delegates descriptor construction and DMA submission to `eip93_send_req()`.

## Dependencies
- Uses Crypto API helpers from `<crypto/aes.h>`, `<crypto/ctr.h>`, and `<crypto/internal/des.h>`, plus DMA mapping support.
- Depends heavily on `eip93-common.c` for request validation, scatterlist normalization, descriptor emission, IV/state handling, and SA formatting.
- Shares `struct eip93_crypto_ctx`, `struct eip93_cipher_reqctx`, and hardware register definitions from `eip93-cipher.h`, `eip93-main.h`, and `eip93-regs.h`.

## Integration Points
- Its algorithm templates are enumerated by `eip93-main.c` and registered only when `EIP93_PE_OPTION_AES` or `EIP93_PE_OPTION_TDES` capability bits match the requested mode.
- Result handling is driven by `eip93-main.c` interrupt processing, which dispatches descriptors tagged with `EIP93_DESC_SKCIPHER` back into `eip93_skcipher_handle_result()`.
- For AES modes, maximum key size is further capped at registration time by `eip93-main.c` according to the hardware option bits.

## Risks
- `eip93_skcipher_decrypt()` mutates the persistent `sa_record` direction bit but the encrypt path does not explicitly clear it, so correct direction semantics rely on `setkey()` or other SA rewrites occurring before subsequent encrypt use.
- `eip93_skcipher_cra_exit()` unmaps `ctx->sa_record_base`, but the DMA address is assigned lazily per request and may not reflect a stable always-mapped lifetime model.
- The file relies on `check_valid_request()` to replace misaligned scatterlists with bounce buffers; performance and memory pressure depend on how often requests miss the alignment contract.

## Test/Build Signals
- Each template sets `CRYPTO_ALG_ASYNC`, and AES modes add `CRYPTO_ALG_NEED_FALLBACK`, indicating expected integration with Crypto API fallback behavior.
- Build-time coupling is explicit through direct use of EIP93 headers and Crypto API key validators.
- Runtime health is signaled by successful `crypto_register_skcipher()` in `eip93-main.c` and by `skcipher_request_complete()` firing from interrupt-driven completions.
