# Research: sources/linux/drivers/crypto/virtio/virtio_crypto_skcipher_algs.c

## Purpose
Implements VirtIO-backed symmetric cipher support for the Linux crypto API, specifically AES-CBC in this file subset.

## Important APIs/data structures
- `struct virtio_crypto_skcipher_ctx`: selected device plus separate encrypt/decrypt session IDs.
- `struct virtio_crypto_sym_request`: per-request wrapper with common transport state, IV copy, and encrypt/decrypt flag.
- Session helpers `virtio_crypto_alg_skcipher_init_session()` / `virtio_crypto_alg_skcipher_close_session()`.
- `__virtio_crypto_skcipher_do_req()`: constructs the data-queue scatterlist request for a symmetric cipher operation.
- `virtio_crypto_algs[]`: algorithm table exposing `cbc(aes)` as `virtio_crypto_aes_cbc`.

## Control flow
`setkey()` validates AES key size, chooses a matching VirtIO crypto device, tears down any prior sessions, and creates separate host sessions for encrypt and decrypt through the control queue. Encrypt/decrypt entry points validate block alignment, attach callback state, and transfer work to queue 0’s crypto engine. The engine worker builds a request header, duplicates the IV into DMA-safe memory, appends source SGs, destination SGs, and a status byte, and submits them to the selected VirtIO data queue. Completion callback translates status, updates the IV when needed, frees temporary allocations, and finalizes the skcipher request.

## Dependencies
- Crypto engine and internal skcipher APIs.
- Scatterwalk and scatterlist helpers.
- Device manager and control-queue transport from the common/core files.

## Integration points
- Uses `virtcrypto_get_dev_node()` to bind transforms to a started device supporting `VIRTIO_CRYPTO_CIPHER_AES_CBC`.
- Uses queue-local engines created by `virtio_crypto_core.c`.
- Registered and unregistered through manager-controlled start/stop paths.

## Risks
- Only CBC(AES) is exposed here despite the broader VirtIO crypto specification.
- Requests always target `data_vq[0]`, so multiqueue queue affinity created in core code is not exploited by this implementation.
- Request construction allocates per-request IV/header/SG arrays; memory pressure can turn ordinary crypto operations into transient failures.

## Test/build signals
- Runtime signal is successful registration of `cbc(aes)` when the host advertises cipher support.
- Request-path correctness depends on host status bytes, SG sizing, and IV copy-back behavior.
- No dedicated test harness exists in the file; integration is through the generic crypto API and a VirtIO crypto host.
