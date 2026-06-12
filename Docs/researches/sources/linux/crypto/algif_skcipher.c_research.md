# Research: sources/linux/crypto/algif_skcipher.c

## Purpose
This file implements the AF_ALG adaptor for symmetric-key ciphers (`skcipher`). It maps the generic AF_ALG socket transport to `crypto_skcipher` requests, including IV handling, stream/chunk processing across TX and RX scatterlists, request-state export/import for continuation, and both synchronous and async I/O execution models.

## Important APIs / Data Structures
- `skcipher_sendmsg()` forwards data buffering to `af_alg_sendmsg()` with the transform IV size.
- `_skcipher_recvmsg()` performs one concrete cipher request against buffered TX data and caller-provided RX buffers.
- `skcipher_recvmsg()` loops until the caller’s receive iterator is consumed or an async-queued/error condition occurs.
- Continuation helpers:
  - `algif_skcipher_export()`
  - `algif_skcipher_done()`
- Binding/setup:
  - `skcipher_bind()`
  - `skcipher_release()`
  - `skcipher_setkey()`
  - `skcipher_accept_parent()`
  - `skcipher_accept_parent_nokey()`
- No-key wrappers `skcipher_*_nokey()` use `skcipher_check_key()`.

## Control Flow
- Accepting a child allocates an `af_alg_ctx`, an IV buffer sized to the transform, and shared wait/SG-list state.
- `skcipher_sendmsg()` captures operation direction and IV via AF_ALG control messages and buffers plaintext/ciphertext pages in the shared TX SGL list.
- `_skcipher_recvmsg()` waits until enough data is available, allocates a request object, builds the RX SGL, determines how much input to process, extracts the corresponding TX SG entries into a per-request SGL, and sets up the `skcipher_request`.
- If previous request state was exported because `MSG_MORE` kept the operation open, it imports that state and sets `CRYPTO_SKCIPHER_REQ_CONT`. If more data remains to be processed later, it sets `CRYPTO_SKCIPHER_REQ_NOTFINAL`.
- The request is then run either synchronously with `crypto_wait_req()` or asynchronously with `algif_skcipher_done()`. On successful completion, the continuation state may be exported back into `ctx->state`.
- Child destruction releases leftover TX data, IV storage, optional continuation state, and the parent reference.

## Dependencies
- Uses AF_ALG shared helpers from `af_alg.c`.
- Uses `crypto/skcipher.h` and `scatterwalk` support.
- Depends on skcipher export/import support from the underlying algorithm when continuation is used.

## Integration Points
- Registers as AF_ALG type `"skcipher"`.
- Works with the generic skcipher frontend and any concrete algorithm that exposes a `crypto_skcipher`.
- Uses AF_ALG’s no-key acceptance semantics to delay child usability until the parent transform is keyed.

## Risks
- Continuation support depends on algorithm state export/import correctness; not all skciphers may behave identically under streaming boundaries.
- Chunk-size alignment is enforced when more data is expected; callers that send partial blocks at the wrong time receive `-EINVAL`.
- The adaptor supports only one in-flight async request per child through AF_ALG shared rules, which can surprise high-throughput callers.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_USER_API_SKCIPHER` is enabled.
- Registration through `af_alg_register_type()` makes `"skcipher"` available to PF_ALG userspace clients.
- Presence of continuation export/import paths is the strongest signal that `MSG_MORE` and segmented recv flows need explicit testing.
