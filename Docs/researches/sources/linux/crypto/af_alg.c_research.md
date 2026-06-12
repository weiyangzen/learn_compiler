# Research: sources/linux/crypto/af_alg.c

## Purpose
This file implements the AF_ALG socket family, the generic userspace transport for kernel crypto operations. It manages algorithm-type registration, socket lifecycle, keying and control-message plumbing, TX/RX scatter-gather buffer ownership, async request bookkeeping, and the common helpers used by the per-type adaptors in `algif_*`.

## Important APIs / Data Structures
- Type registry:
  - `af_alg_register_type()`
  - `af_alg_unregister_type()`
  - internal `alg_get_type()`
- Socket lifecycle:
  - `alg_bind()`
  - `af_alg_accept()`
  - `af_alg_release()`
  - `af_alg_release_parent()`
  - `alg_create()`
- Shared SG/request helpers:
  - `af_alg_free_sg()`
  - `af_alg_count_tsgl()`
  - `af_alg_pull_tsgl()`
  - `af_alg_wmem_wakeup()`
  - `af_alg_wait_for_data()`
  - `af_alg_sendmsg()`
  - `af_alg_free_resources()`
  - `af_alg_async_cb()`
  - `af_alg_poll()`
  - `af_alg_alloc_areq()`
  - `af_alg_get_rsgl()`
- Core structures are `struct alg_sock`, `struct af_alg_ctx`, `struct af_alg_tsgl`, `struct af_alg_rsgl`, and `struct af_alg_async_req`, all defined in AF_ALG headers.

## Control Flow
- AF_ALG startup registers a custom `proto` plus `PF_ALG` socket family. `alg_create()` only accepts `SOCK_SEQPACKET`.
- `alg_bind()` validates the sockaddr fields, finds or auto-loads the named type adaptor, calls the adaptor’s `bind()` callback to allocate a transform-specific parent object, and stores it in the socket if the socket has no accepted children.
- `alg_setsockopt()` handles generic AF_ALG configuration like key setup, authsize, and DRBG entropy by delegating to the bound type adaptor.
- `af_alg_accept()` allocates a child socket, asks the type adaptor to prepare child private state, manages `refcnt` and `nokey_refcnt`, and switches to the no-key ops table when the adaptor returns `-ENOKEY` but provides an `accept_nokey` path.
- `af_alg_sendmsg()` is the shared TX path: it parses control messages (IV, operation, AEAD assoclen), appends user data into the TX SGL list, respects memory accounting/backpressure, and records whether more data is expected.
- `af_alg_get_rsgl()` extracts output iovecs into pinned RX SG tables, while `af_alg_alloc_areq()` and `af_alg_free_resources()` manage the request object and enforce a single in-flight async request per child socket.
- `af_alg_poll()` exposes readiness based on pending TX data and writable-buffer budget.

## Dependencies
- Depends on the socket layer, security hooks, scatterlist APIs, memory accounting, and optionally the key retention subsystem for `ALG_SET_KEY_BY_KEY_SERIAL`.
- Consumed by `algif_hash.c`, `algif_skcipher.c`, `algif_rng.c`, and `algif_aead.c`.
- Uses crypto UAPI definitions from `<crypto/if_alg.h>` and `<linux/crypto.h>`.

## Integration Points
- Type adaptors register `struct af_alg_type` instances here; the built-in registry then routes bind/accept/send/recv behavior by name such as `"hash"`, `"skcipher"`, `"rng"`, and `"aead"`.
- The key-serial path integrates with `user`, `logon`, `encrypted`, and `trusted` key types.
- Shared SG helpers let each adaptor focus on its crypto request type rather than buffer ownership mechanics.
- `MODULE_ALIAS_NETPROTO(AF_ALG)` exposes the module as the AF_ALG net protocol provider.

## Risks
- The TX and RX SG ownership model is subtle; leaks, double-put bugs, or incorrect pin/unpin behavior would be serious.
- The single-in-flight AIO rule is enforced manually through `ctx->inflight`; misuse can produce hard-to-debug `-EBUSY` behavior.
- The no-key accept path is security-sensitive: refcounts and state transitions must prevent child sockets from bypassing key checks.
- Control-message parsing must validate lengths precisely because IV and AEAD associated-data metadata come directly from userspace.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_USER_API` is enabled.
- Exported symbols show it is common infrastructure for multiple userspace protocol modules.
- Presence of key-serial support and async I/O callbacks signals multiple privilege and completion-model combinations worth testing.
- Registration via `module_init()`/`module_exit()` plus `MODULE_ALIAS_NETPROTO(AF_ALG)` confirms it is the root of the PF_ALG socket family.
