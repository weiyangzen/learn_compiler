# Research: sources/linux/crypto/acompress.c

## Purpose
This file implements the asynchronous compression (`acomp`) type frontend for the kernel crypto API. It allocates compression transforms, bridges sync and async implementations, handles request chaining between virtual and scatterlist forms, and exposes helper infrastructure for per-CPU streams and scatterwalk-style buffer traversal.

## Important APIs / Data Structures
- `crypto_acomp_type` is the type descriptor used by `crypto_alloc_tfm()`.
- `crypto_alloc_acomp()` and `crypto_alloc_acomp_node()` allocate transforms.
- `crypto_acomp_compress()` and `crypto_acomp_decompress()` are the main request entry points.
- `crypto_register_acomp()`, `crypto_unregister_acomp()`, and the plural variants expose registration.
- `struct acomp_req_chain` state is used to temporarily rewrite request completion callbacks and convert virtual buffers into SG-backed requests.
- `struct crypto_acomp_streams` and `struct crypto_acomp_stream` provide per-CPU context caching with lazy workqueue-backed expansion.
- `acomp_walk_*` helpers provide generic source/destination traversal over SG or linear buffers.

## Control Flow
- Transform initialization begins in `crypto_acomp_init_tfm()`. If the selected algorithm is not already an `acomp` type, the file falls back to sync-compression async wrappers. For async algorithms it may also allocate a synchronous fallback transform used by on-stack requests or non-DMA flows.
- Request submission flows through `crypto_acomp_compress()` or `crypto_acomp_decompress()`. If the transform natively supports virtual requests or the request already uses scatterlists, the operation dispatches directly. Otherwise it enters `acomp_do_req_chain()`.
- `acomp_do_req_chain()` saves the original callback, converts virtual buffers to SG entries when needed, dispatches the real operation, and restores the original request state on synchronous completion or in `acomp_reqchain_done()` on async completion.
- Stream allocation is lazy: `crypto_acomp_alloc_streams()` allocates the per-CPU array and one initial context, `_crypto_acomp_lock_stream_bh()` locks the local stream or schedules deferred context creation, and `crypto_acomp_free_streams()` tears everything down.
- Buffer walking helpers split traversal into `acomp_walk_virt()`, `acomp_walk_next_src()/dst()`, and `acomp_walk_done_src()/dst()`.

## Dependencies
- Uses `crypto/internal/acompress.h` for the type contract.
- Uses `compress.h` for shared compression helpers and sync-wrapper support.
- Depends on scatterlist/scatterwalk helpers, per-CPU allocation, workqueues, and CPU masks.
- Integrates with generic registration and transform allocation logic provided elsewhere in the crypto core.

## Integration Points
- Algorithms register through `crypto_register_acomp()` after `comp_prepare_alg()` clears/sets type flags.
- Sync compression implementations can be exposed through the async frontend via `crypto_init_scomp_ops_async()`.
- Exported stream helpers are intended for algorithm implementations that want reusable per-CPU compression contexts.
- Exported walk helpers allow algorithm code to process mixed SG/linear requests consistently.

## Risks
- The file explicitly rejects on-stack requests to async transforms with `-EAGAIN`; callers that ignore that rule can mis-handle lifetime.
- Request chaining mutates callback/data fields, so bugs in save/restore paths can corrupt caller state.
- Fallback allocation and `MAX_SYNC_COMP_REQSIZE` enforcement are critical for keeping synchronous bridge requests bounded.
- Per-CPU stream creation is lazy and partially asynchronous; callers must tolerate temporarily borrowing the first possible CPU stream.

## Test / Build Signals
- Built when `CONFIG_CRYPTO_ACOMP2` is enabled, with `crypto_acompress-y := acompress.o scompress.o`.
- Module metadata identifies it as the asynchronous compression type provider.
- Exported symbols indicate it is foundational API infrastructure rather than a leaf algorithm.
- Presence of node allocation, per-CPU streams, and SG walking suggests both NUMA and scatterlist-heavy test coverage are relevant.
