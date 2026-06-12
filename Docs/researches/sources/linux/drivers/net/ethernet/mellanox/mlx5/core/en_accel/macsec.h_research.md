# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/macsec.h

## Purpose
`macsec.h` exposes the mlx5e MACsec offload interface to netdev setup and datapath code. It provides real declarations when `CONFIG_MLX5_MACSEC` is enabled and no-op stubs when MACsec support is not built.

## Important APIs/Data Structures
- Lifecycle functions: `mlx5e_macsec_build_netdev()`, `mlx5e_macsec_init()`, and `mlx5e_macsec_cleanup()`.
- TX datapath functions: `mlx5e_macsec_handle_tx_skb()` and `mlx5e_macsec_tx_build_eseg()`.
- RX datapath function: `mlx5e_macsec_offload_handle_rx_skb()`.
- `mlx5e_macsec_skb_is_offload()` checks SKB metadata destination type `METADATA_MACSEC`.
- `mlx5e_macsec_is_rx_flow()` tests CQE flow-table metadata using `MLX5_MACSEC_METADATA_MARKER()`.

## Control Flow
Enabled builds let the netdev install MACsec offload ops, initialize driver context, classify TX SKBs carrying MACsec metadata, mark TX WQEs, and handle RX packets identified by CQE metadata. Disabled builds return false or success and perform no work, allowing common mlx5e code to call these helpers unconditionally.

## Dependencies
The enabled branch depends on mlx5 core driver types, `<net/macsec.h>`, `<net/dst_metadata.h>`, and `lib/macsec_fs.h` for flow-steering metadata markers and MACsec rule handling.

## Integration Points
Netdev creation calls `mlx5e_macsec_build_netdev()`. Device setup/teardown uses `mlx5e_macsec_init()` and cleanup. TX paths use `mlx5e_macsec_skb_is_offload()`, `mlx5e_macsec_handle_tx_skb()`, and `mlx5e_macsec_tx_build_eseg()`. RX paths use `mlx5e_macsec_is_rx_flow()` and `mlx5e_macsec_offload_handle_rx_skb()`.

## Risks
Metadata classification must agree with the flow-steering rules created in `macsec.c` and `lib/macsec_fs.h`; otherwise packets may skip required security processing or be handled as MACsec incorrectly. The enabled and disabled branches must keep signatures compatible. RX marker interpretation depends on CQE metadata layout.

## Test/Build Signals
Build signals include successful mlx5e compilation with and without `CONFIG_MLX5_MACSEC`. Runtime signals include MACsec offload ops appearing only on capable devices, TX SKBs with MACsec metadata being offloaded, RX CQE metadata identifying decrypted flows, and no behavior change in builds without MACsec.
