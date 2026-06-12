# Research: sources/linux/crypto/algif_aead.c

## Purpose
This file implements the AF_ALG adaptor for AEAD algorithms. It bridges the generic socket transport in `af_alg.c` to `crypto_aead` requests, handling AEAD-specific framing such as associated-data length, tag sizing, IV handling, and the difference between encryption and decryption output lengths.

## Important APIs / Data Structures
- `aead_sendmsg()` forwards TX buffering to `af_alg_sendmsg()` with the transform IV size.
- `_aead_recvmsg()` performs the actual AEAD request setup and execution.
- `aead_recvmsg()` loops over output buffers and handles async-queued returns.
- Parent/child setup and binding:
  - `aead_bind()`
  - `aead_release()`
  - `aead_setkey()`
  - `aead_setauthsize()`
  - `aead_accept_parent()`
  - `aead_accept_parent_nokey()`
- No-key wrappers `aead_*_nokey()` enforce delayed key validation on child sockets accepted before a key is installed.

## Control Flow
- Parent binding allocates a `crypto_aead` transform. Accepting a child allocates an `af_alg_ctx`, an IV buffer sized to the transform, and shared wait/SG-list state.
- `aead_sendmsg()` stores control metadata such as encrypt/decrypt op, IV, and associated-data length in the shared AF_ALG context while buffering TX pages.
- `_aead_recvmsg()` waits for enough TX data, validates that at least AAD plus a tag for decryption are present, computes the output length, allocates an async request object, copies the IV, and converts the caller’s receive buffers into RX SGs.
- It then extracts the needed TX SG entries, copies AAD from source to destination unchanged, sets up `aead_request_set_crypt()` and `aead_request_set_ad()`, and runs `crypto_aead_encrypt()` or `crypto_aead_decrypt()` either synchronously or asynchronously.
- `aead_recvmsg()` may invoke `_aead_recvmsg()` multiple times as long as the caller provided more output iovecs.

## Dependencies
- Depends on `af_alg.c` for all socket-family, SG, readiness, and async request infrastructure.
- Uses the AEAD frontend from `aead.c`.
- Requires scatterwalk helpers for copying associated data between SG lists.

## Integration Points
- Registers a `struct af_alg_type` named `"aead"` with AF_ALG.
- Userspace config through `ALG_SET_AEAD_AUTHSIZE` and sendmsg control messages maps directly onto `crypto_aead_setauthsize()` and request metadata.
- Consumes the no-key accept mechanism implemented by `af_alg.c`.

## Risks
- AEAD framing is easy to misuse: wrong associated-data length or mismatched output sizing can corrupt request interpretation.
- The code intentionally copies AAD from TX SG to RX SG even for in-place caller intent; mistakes in that copy range would break authentication.
- Partial-output handling is subtle because output buffer shortage is translated into reduced input consumption for chunked/AIO behavior.
- Decryption failures propagate `-EBADMSG`, and callers must be prepared for that semantic difference from ordinary I/O errors.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_USER_API_AEAD` is enabled.
- Module metadata identifies it as the AEAD kernel crypto API userspace interface.
- Registration through `af_alg_register_type()` is the direct runtime availability signal for `"aead"` sockets.
