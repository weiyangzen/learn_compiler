# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_utils.h

## Purpose
`ktls_utils.h` defines shared mlx5e kTLS data layouts, WQE size/fetch macros, progress-state constants, and add/delete/resync entry points used by TX and RX TLS offload code.

## Important APIs/Data Structures
- TX/RX lifecycle prototypes: `mlx5e_ktls_add_tx()`, `mlx5e_ktls_del_tx()`, `mlx5e_ktls_add_rx()`, `mlx5e_ktls_del_rx()`, and `mlx5e_ktls_rx_resync()`.
- `union mlx5e_crypto_info` stores generic TLS crypto info or AES-GCM-128/256 TLS 1.2 layouts.
- `struct mlx5e_set_tls_static_params_wqe`, `struct mlx5e_set_tls_progress_params_wqe`, and `struct mlx5e_get_tls_progress_params_wqe` describe hardware WQEs used for TLS context programming and progress reads.
- `MLX5E_TLS_SET_STATIC_PARAMS_WQEBBS`, `MLX5E_TLS_SET_PROGRESS_PARAMS_WQEBBS`, and `MLX5E_KTLS_GET_PROGRESS_WQEBBS` give WQE size in work-queue basic blocks.
- Fetch macros wrap `mlx5e_fetch_wqe()` with concrete TLS WQE types.

## Control Flow
This header has no executable flow except macros. Callers allocate or fetch queue space, cast it to the appropriate TLS WQE struct through the macros, and then pass it to builder functions declared at the bottom of the file. Lifecycle functions are implemented by TX and RX kTLS source files.

## Dependencies
It depends on `<net/tls.h>` for TLS context direction and crypto structures, `en.h` for mlx5e queue helpers and WQE definitions, and mlx5 hardware segment types such as control, UMR, TLS static, TLS progress, and GET_PSV segments.

## Integration Points
`ktls_tx.c` uses the WQE sizes and fetch macros for static/progress/DUMP posting. `ktls_txrx.c` uses the WQE structs and crypto union to fill hardware contexts. RX kTLS code uses the same definitions for TIR programming and progress-parameter reads. Generic TLS setup code calls the add/delete/resync prototypes through this interface.

## Risks
Struct layout and WQE size macros must stay aligned with firmware expectations and SQ stop-room calculations. The crypto union currently covers only TLS 1.2 AES-GCM-128/256, so callers must validate cipher type before relying on layout-specific fields. Fetch macros assume the caller reserved sufficient queue space.

## Test/Build Signals
Build signals include successful compilation of both TX and RX kTLS objects and no size mismatch in WQE basic-block calculations. Runtime signals are firmware acceptance of static/progress WQEs, correct GET_PSV completion handling, and stable behavior when TLS is enabled for only TX, only RX, or both.
