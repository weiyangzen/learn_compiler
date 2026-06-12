# Research: sources/linux/crypto/algif_hash.c

## Purpose
This file implements the AF_ALG adaptor for hash algorithms. It allows userspace to stream data into an `ahash` transform over a socket, finalize the digest on demand, clone in-progress hash state across accepted sockets, and optionally defer key validation to child sockets in the no-key path.

## Important APIs / Data Structures
- `struct hash_ctx` stores one `af_alg_sgl`, optional digest buffer, a `crypto_wait`, message length metadata, a `more` flag, and an embedded `ahash_request`.
- Data-path functions:
  - `hash_sendmsg()`
  - `hash_recvmsg()`
  - `hash_accept()`
- Buffer helpers:
  - `hash_alloc_result()`
  - `hash_free_result()`
- Binding/setup:
  - `hash_bind()`
  - `hash_release()`
  - `hash_setkey()`
  - `hash_accept_parent()`
  - `hash_accept_parent_nokey()`
- No-key wrappers `hash_*_nokey()` use `hash_check_key()` to switch a child socket out of no-key mode once the parent transform has been keyed.

## Control Flow
- Accepting a child socket allocates a request context sized for the underlying `crypto_ahash` request size and initializes the embedded request with a completion callback.
- `hash_sendmsg()` has two modes:
  - single-shot digest when the entire message arrives without `MSG_MORE`,
  - streaming update/finup/final semantics when `MSG_MORE` spans multiple sends.
- It repeatedly extracts user buffers into an SG list, initializes the hash if starting a streaming request, and dispatches `digest`, `update`, `finup`, or `final` as appropriate.
- `hash_recvmsg()` ensures a result buffer exists, initializes/finalizes the hash if needed, copies out up to the digest size, and marks truncation when the caller requested fewer bytes.
- `hash_accept()` can clone in-progress state by exporting the parent request state before `af_alg_accept()` and importing it into the child afterward when `ctx->more` is true.

## Dependencies
- Uses `af_alg.c` for socket lifecycle and SG extraction.
- Uses the `ahash` API from `ahash.c`.
- Depends on the generic crypto wait/completion helper pattern.

## Integration Points
- Registers as AF_ALG type `"hash"`.
- Works with both keyed and unkeyed hashes through `crypto_ahash_setkey()`.
- Uses ahash export/import support to enable stateful `accept()` semantics, which is a notable capability compared with simpler stateless adaptors.

## Risks
- Streaming state is split across `ctx->more`, exported/imported algorithm state, and an optional cached result buffer; inconsistencies here can produce silent digest errors.
- The result buffer is sensitive material for keyed hashes and is explicitly zero-freed, so cleanup paths matter.
- The no-key child transition relies on synchronized parent/child state and reference counters.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_USER_API_HASH` is enabled.
- Registration through `af_alg_register_type()` publishes the `"hash"` PF_ALG type.
- Export/import support in the accept path is the clearest signal that resumable-hash behavior should be validated.
