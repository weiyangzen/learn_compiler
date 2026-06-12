# Research: sources/linux/drivers/crypto/virtio/virtio_crypto_akcipher_algs.c

## Purpose
Implements the VirtIO crypto asymmetric-cipher integration for RSA operations. It maps Linux `akcipher` requests and RSA key setup into VirtIO control-queue session creation and data-queue request submission.

## Important APIs/data structures
- `struct virtio_crypto_akcipher_ctx`: holds selected VirtIO device, session validity, session ID, and RSA key-size metadata.
- `struct virtio_crypto_akcipher_request`: per-request transport wrapper with temporary source/destination buffers and opcode.
- `virtio_crypto_rsa_set_key()`: parses RSA keys and creates host sessions.
- `virtio_crypto_rsa_do_req()` / `__virtio_crypto_akcipher_do_req()`: build and queue VirtIO data requests.
- `virtio_crypto_akcipher_algs[]`: registers `rsa` and `pkcs1pad(rsa)` algorithm variants.

## Control flow
Key setup parses public/private RSA material through `rsa_parse_*_key()`, derives modulus size with MPI helpers, selects a started VirtIO crypto device, and sends an `AKCIPHER_CREATE_SESSION` control request. Encrypt/decrypt entry points attach callback/data-queue state and transfer the request to the queue-local crypto engine. The engine worker allocates request headers and bounce buffers, copies SG input into a linear source buffer, submits a four-SG VirtIO request, and completion callback copies the returned data back into the destination scatterlist before finalizing the akcipher request.

## Dependencies
- Linux crypto engine and internal RSA/akcipher helpers.
- VirtIO crypto UAPI definitions.
- Device-selection helpers from `virtio_crypto_mgr.c`.

## Integration points
- Uses `virtio_crypto_ctrl_vq_request()` from core code for session management.
- Registers algorithms only when `virtcrypto_algo_is_supported()` reports RSA support on a started device.
- Finalization runs on per-data-queue crypto engines supplied by `virtio_crypto_core.c`.

## Risks
- Request data is fully linearized into temporary buffers, which adds memory pressure and makes large-key or large-payload operations allocation-sensitive.
- Only encrypt/decrypt are implemented in this file; signing/verification behavior is not exposed here.
- Error paths collapse host status to generic kernel errors, so transport versus crypto failures are not deeply distinguished.

## Test/build signals
- Runtime signal is successful registration of `rsa` and `pkcs1pad(rsa)` when the host advertises `VIRTIO_CRYPTO_SERVICE_AKCIPHER`.
- Build signal comes from successful linkage against MPI, RSA parsing, VirtIO UAPI, and crypto-engine APIs.
- No file-local selftests are present.
