# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/en_accel.h

## Purpose

This header is the central TX/RX acceleration shim for mlx5e Ethernet. It combines kTLS, IPsec, PSP, MACsec, and Geneve software-parser offload hooks into the generic TX path and provides common acceleration initialization and cleanup helpers.

## Important APIs/Data Structures

- `struct mlx5e_accel_tx_state` aggregates per-packet TX state for enabled accelerators: TLS, IPsec, and PSP.
- `mlx5e_accel_tx_begin` lets each enabled accelerator inspect and prepare an SKB before normal WQE construction.
- `mlx5e_accel_tx_ids_len` returns extra inline/data length needed by accelerators, notably PSP or IPsec trailers.
- `mlx5e_accel_tx_eseg` writes accelerator-specific Ethernet segment metadata, including IPsec, MACsec, PSP, and Geneve SWP fields.
- `mlx5e_accel_tx_finish` lets accelerators patch the final WQE and inline trailer.
- `mlx5e_accel_init_rx`, `mlx5e_accel_cleanup_rx`, `mlx5e_accel_init_tx`, and `mlx5e_accel_cleanup_tx` initialize or release RX/TX accelerator subsystems.

## Control Flow

The generic transmit path calls `mlx5e_accel_tx_begin` before building a WQE; if any enabled accelerator rejects or consumes the SKB, TX stops. It then asks for extra data length, fills the base WQE, calls `mlx5e_accel_tx_eseg` to set hardware parser and metadata fields, and finishes with `mlx5e_accel_tx_finish` to write accelerator-specific WQE trailer data. RX/TX initialization sets up PSP flow steering first, then kTLS where applicable; cleanup reverses those resources.

## Dependencies

The header depends on Linux SKB and netdevice APIs, mlx5e core TX/RX types, IPsec RX/TX helpers, kTLS headers, MACsec, PSP, and optional Geneve support. Feature blocks are controlled by kernel config options such as `CONFIG_MLX5_EN_TLS`, `CONFIG_MLX5_EN_IPSEC`, `CONFIG_MLX5_EN_PSP`, `CONFIG_MLX5_MACSEC`, and `CONFIG_GENEVE`.

## Integration Points

This file is included by the mlx5e TX datapath so accelerator logic is applied uniformly. It also connects device feature setup with accelerator subsystems through initialization helpers and uses tunnel SWP metadata for Geneve encapsulated traffic.

## Risks

The order of accelerator handling matters because multiple offload domains can touch the same SKB or WQE fields. Conditional compilation means behavior changes sharply with config options. `MLX5E_ACCEL_ESEG_LEN` defines the WQE segment portion touched by accelerators; changes to WQE layout or offload fields must preserve this boundary.

## Test/Build Signals

Build signals include successful compilation under different accelerator config combinations. Runtime signals include hardware TLS/IPsec/MACsec/PSP transmissions, Geneve checksum offload with encapsulated SKBs, and clean accelerator init/cleanup during channel open and close.
