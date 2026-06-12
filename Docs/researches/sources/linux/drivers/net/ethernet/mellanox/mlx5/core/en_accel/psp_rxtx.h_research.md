# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/psp_rxtx.h

## Purpose
`psp_rxtx.h` defines the PSP datapath interface for mlx5e TX and RX packet processing, including metadata decoding, per-SKB offload-state storage, WQE helpers, and disabled-build stubs.

## Important APIs/Data Structures
- Metadata macros decode CQE `ft_metadata`: marker bits, PSP syndrome, and handle/object id.
- `struct mlx5e_accel_tx_psp_state` carries trailer length, key id, SPI, inner protocol, and PSP version for a TX SKB.
- `mlx5e_psp_is_offload_state()` tests whether TX state requires PSP WQE additions.
- `mlx5e_psp_is_offload()` checks for a PSP association on an SKB under RCU.
- TX hooks include `mlx5e_psp_handle_tx_skb()`, `mlx5e_psp_tx_build_eseg()`, `mlx5e_psp_handle_tx_wqe()`, `mlx5e_psp_txwqe_build_eseg_csum()`, and `mlx5e_psp_tx_ids_len()`.
- RX hooks include `mlx5e_psp_is_rx_flow()` and `mlx5e_psp_offload_handle_rx_skb()`.

## Control Flow
For enabled builds, TX code first checks SKB association, lets `psp_rxtx.c` encapsulate and fill state, then uses ESEG and inline-segment helpers when building the WQE. Checksum helper adjusts outer/inner checksum flags based on the stored inner protocol and SKB checksum mode. RX code uses the metadata marker to route PSP completions to the PSP RX handler. Disabled builds return false or zero and perform no work.

## Dependencies
The header depends on SKB, XFRM, PSP, mlx5e queue/WQE types, and IP protocol constants. It also uses `psp_skb_get_assoc_rcu()` from the PSP stack.

## Integration Points
`psp_rxtx.c` implements the non-inline functions. Generic mlx5e TX code uses this header to reserve trailer inline bytes, set checksum offload flags, and program ESEG metadata. RX completion code uses metadata helpers to invoke PSP receive processing.

## Risks
CQE metadata bit definitions must match the flow-steering modify-header actions in `psp.c`. `tailen != 0` is the state discriminator, so state must be zero-initialized for non-PSP packets. Checksum flag selection is sensitive to tunnel vs transport mode and GSO behavior.

## Test/Build Signals
Build signals include successful compilation with and without PSP support. Runtime signals include PSP-associated TX SKBs getting a trailer inline segment and key metadata, RX PSP packets being detected by marker bits, inner checksum counters moving for GSO/partial checksum traffic, and normal packets bypassing all PSP paths.
