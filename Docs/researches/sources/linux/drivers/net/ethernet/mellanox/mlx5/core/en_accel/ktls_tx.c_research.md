# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_tx.c

## Purpose
`ktls_tx.c` implements mlx5e transmit-side kernel TLS offload. It allocates TLS-capable TIS objects, creates/destroys hardware DEKs, attaches a private TLS TX context to the kernel TLS socket context, posts TLS static/progress WQEs, handles out-of-order retransmit resync with DUMP WQEs, and accounts TX TLS software/debugfs statistics.

## Important APIs/Data Structures
- `mlx5e_ktls_get_stop_room()` computes SQ stop-room needed for TLS parameter WQEs, DUMP WQEs, and a fence NOP.
- `mlx5e_ktls_add_tx()` and `mlx5e_ktls_del_tx()` are the TX add/delete hooks declared in `ktls_utils.h`.
- `mlx5e_ktls_handle_tx_skb()` is the per-SKB TX fast path that posts initial context WQEs, detects sequence gaps, and returns the TLS TIS number through `struct mlx5e_accel_tx_tls_state`.
- `struct mlx5e_ktls_offload_context_tx` stores `expected_seq`, `tisn`, pending-post state, copied TLS crypto info, TLS core TX context, DEK pointer, stats, and async-create error state.
- `struct mlx5e_tls_tx_pool` recycles pre-created private TX contexts with async TIS create/destroy work.
- `struct tx_sync_info` carries TLS record sequence, resync byte count, and retained record fragments for DUMP WQE posting.

## Control Flow
Initialization creates a shared TLS DEK pool when the device supports kTLS and creates a TX context pool when TX offload is supported. Adding a TX TLS context pops a pre-created private context, copies AES-GCM-128 or AES-GCM-256 crypto info, creates a key in the DEK pool, records the expected TCP sequence, and stores the private pointer in the kernel TLS driver context.

On TX, the first data SKB for a context posts static params, progress params, and a fence NOP. If the SKB TCP sequence differs from `expected_seq`, the code looks up the TLS record under `tx_ctx->lock`, computes how much prior record data must be replayed, posts resync params, and emits DUMP WQEs split by SQ hardware MTU. Normal completion unmaps DUMP DMA and releases retained page refs. Deletion destroys the DEK and pushes the private context back into the pool.

## Dependencies
This file depends on kernel TLS APIs (`tls_get_ctx()`, `tls_offload_ctx_tx()`, `tls_get_record()`), mlx5 send queue helpers, mlx5 command async APIs, mlx5 crypto DEK pool helpers, debugfs, DMA/page reference handling, `ktls_txrx.h`, and `ktls_utils.h`.

## Integration Points
The TX datapath calls `mlx5e_ktls_handle_tx_skb()` before building the regular Ethernet WQE and later uses `mlx5e_ktls_handle_tx_wqe()` from `ktls_txrx.h` to write the TIS number. SQ completion uses `mlx5e_ktls_tx_try_handle_resync_dump_comp()` to divert DUMP completions. TLS device setup/teardown calls `mlx5e_ktls_init_tx()` and `mlx5e_ktls_cleanup_tx()`. The hardware WQE payload builders live in `ktls_txrx.c`.

## Risks
Sequence tracking is strict: missing TLS record metadata, a packet overlapping a TLS start marker, or stale retransmit data causes packet drop. Resync DUMP WQEs retain page refs and DMA mappings, so every error and completion path must keep refcounts balanced. The pool uses async firmware commands and can silently skip replenishment on allocation failure, falling back to blocking creation. Only TLS 1.2 AES-GCM-128/256 is accepted. Stop-room sizing must remain in sync with worst-case DUMP fragmentation.

## Test/Build Signals
Build coverage requires `CONFIG_MLX5_EN_TLS`, TLS structs, mlx5 TLS opmods, and crypto DEK helpers. Runtime signals include successful TLS TX context creation, `tx_tls_ctx`/`tx_tls_del` stats movement, debugfs `tx/pool_size`, encrypted packet/byte counters, `tls_ooo` and DUMP packet counters during retransmits, and absence of DMA mapping or page-ref leaks across channel close and TLS teardown.
