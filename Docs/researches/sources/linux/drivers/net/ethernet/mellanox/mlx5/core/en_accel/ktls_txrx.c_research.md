# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ktls_txrx.c

## Purpose
`ktls_txrx.c` builds the hardware TLS static-parameter and progress-parameter WQEs shared by mlx5e kTLS TX and RX paths. It translates kernel TLS crypto material and resync sequence numbers into mlx5 UMR/SET_PSV command segments.

## Important APIs/Data Structures
- `mlx5e_ktls_build_static_params()` fills `struct mlx5e_set_tls_static_params_wqe`.
- `mlx5e_ktls_build_progress_params()` fills `struct mlx5e_set_tls_progress_params_wqe`.
- `fill_static_params()` writes TLS version, encryption standard, salt/GCM IV, initial record number, resync TCP sequence, and DEK index into the inline TLS static context.
- `fill_progress_params()` sets next record TCP sequence plus tracker/authentication states.
- `union mlx5e_crypto_info` from `ktls_utils.h` provides the accepted AES-GCM crypto layouts.

## Control Flow
Static WQE construction selects a TX TIS opmod or RX TIR opmod based on `enum tls_offload_ctx_dir`, programs the UMR control segment for inline TLS static parameters, optionally fences the WQE, and delegates crypto-field filling. Progress WQE construction similarly selects TX or RX opmod, emits an SET_PSV WQE, optionally fences it, and initializes hardware tracker state to start with no authentication offload.

## Dependencies
The file depends on mlx5 WQE layout macros, TLS cipher constants from `<net/tls.h>`, endian conversion helpers, `ktls_utils.h` WQE structs, and `ktls_txrx.h` declarations. It assumes mlx5 firmware layouts named `tls_static_params` and `tls_progress_params`.

## Integration Points
`ktls_tx.c` calls these builders when posting initial TX context WQEs and out-of-order resync params. The RX kTLS implementation, declared through `ktls_txrx.h`, uses the same builders for TIR-side static/progress configuration. The WQEs are fetched through macros in `ktls_utils.h` and completed through normal SQ/ICOSQ paths.

## Risks
Unsupported cipher types only warn and return from the filler, leaving the caller with a structurally posted but semantically invalid WQE if validation was missed earlier. Firmware field constants such as TLS version, encryption standard, tracker state, and auth state must match the device ABI. Record sequence byte order and salt placement are security-sensitive.

## Test/Build Signals
Build signals include successful compilation with `CONFIG_MLX5_EN_TLS`, correct sizes for `MLX5E_TLS_SET_STATIC_PARAMS_WQEBBS` and `MLX5E_TLS_SET_PROGRESS_PARAMS_WQEBBS`, and availability of TX/RX TLS opmods. Runtime signals are successful TLS offload setup for AES-GCM-128/256, correct resync after retransmit or RX sync events, and firmware accepting UMR/SET_PSV WQEs without syndrome.
