# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_txrx.h

## Purpose
`ktls_txrx.h` is the conditional TX/RX datapath interface for mlx5e kTLS acceleration. It exposes the functions and small inline helpers needed by normal TX/RX queue code while compiling to no-op fallbacks when TLS offload is disabled.

## Important APIs/Data Structures
- `struct mlx5e_accel_tx_tls_state` carries the TLS TIS number selected by `mlx5e_ktls_handle_tx_skb()`.
- `mlx5e_ktls_get_stop_room()` reports additional TX SQ stop-room requirements.
- `mlx5e_ktls_handle_tx_skb()` and `mlx5e_ktls_handle_rx_skb()` are per-packet hooks.
- Completion hooks include `mlx5e_ktls_handle_ctx_completion()`, `mlx5e_ktls_handle_get_psv_completion()`, and `mlx5e_ktls_tx_handle_resync_dump_comp()`.
- RX resync helpers include `mlx5e_ktls_rx_resync_async_request_cancel()`, `mlx5e_ktls_rx_handle_resync_list()`, and `mlx5e_ktls_rx_pending_resync_list()`.

## Control Flow
When `CONFIG_MLX5_EN_TLS` is enabled, queue code can call the declarations provided here and use inline tests to decide whether a completion or pending RX resync list needs kTLS handling. `mlx5e_ktls_handle_tx_wqe()` writes the selected TIS number into the WQE control segment. When the config is disabled, the same call sites see zero stop-room, false predicates, and empty RX handling.

## Dependencies
The enabled path depends on `<net/tls.h>`, `en.h`, and `en/txrx.h` for TLS direction, queue, CQE, SKB, and WQE types. The disabled path intentionally keeps only enough type visibility for inline stubs used by common datapath code.

## Integration Points
This header is included by mlx5e TX/RX datapath code and by kTLS implementation files. It bridges `ktls_tx.c`/RX kTLS code into generic queue handling without forcing all builds to link TLS offload implementation objects.

## Risks
The enabled and disabled branches must keep compatible signatures so call sites compile under both configurations. `mlx5e_ktls_tx_try_handle_resync_dump_comp()` depends on `wi->resync_dump_frag_page` being a reliable discriminator for DUMP WQE completions. TX WQE handling assumes `state->tls_tisn` was initialized only after successful TLS SKB handling.

## Test/Build Signals
Build signals are successful mlx5e compilation with and without `CONFIG_MLX5_EN_TLS`. Runtime signals include correct SQ stop-room accounting, DUMP completions bypassing normal TX completion accounting, RX resync polling only when the pending bit and budget allow it, and WQEs carrying the expected TLS TIS number.
