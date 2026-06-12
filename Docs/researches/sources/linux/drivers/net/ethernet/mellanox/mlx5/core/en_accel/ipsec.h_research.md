# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en_accel/ipsec.h

## Purpose

This header defines the shared mlx5e IPsec offload data model and public interfaces. It is the contract among XFRM control-plane code, flow steering, hardware SA object management, RX/TX data paths, and statistics.

## Important APIs/Data Structures

- `struct aes_gcm_keymat`, `struct mlx5_replay_esn`, `struct mlx5_ipsec_lft`, `struct mlx5e_ipsec_addr`, and `struct upspec` model the cryptographic, replay, lifetime, address, and upper-protocol fields programmed into hardware.
- `struct mlx5_accel_esp_xfrm_attrs` is the main SA attribute payload for ESP offload.
- `enum mlx5_ipsec_cap` describes hardware/software capabilities such as crypto, ESN, packet offload, tunnel, priority, ESP-in-UDP, and RoCE.
- `struct mlx5e_ipsec`, `struct mlx5e_ipsec_sa_entry`, and `struct mlx5e_ipsec_pol_entry` are the top-level device context, SA object, and policy object.
- Public declarations cover netdevice init/cleanup, flow-steering lifecycle, SA object create/free/modify, ASO query/init/cleanup, stats readout, MPV events, and capability probing.

## Control Flow

Control-plane code fills `mlx5_accel_esp_xfrm_attrs` or `mlx5_accel_pol_xfrm_attrs`, passes entries into flow-steering add functions, and creates hardware SA contexts through the offload helpers. RX/TX paths use SA entries stored in `x->xso.offload_handle` or xarray maps. Packet-offload ASO state is initialized and queried through the ASO declarations.

## Dependencies

The header depends on mlx5 device definitions, kernel XFRM types, ID allocation, mlx5 ASO support, and devcom. It conditionally exposes real APIs under `CONFIG_MLX5_EN_IPSEC`; otherwise it provides no-op helpers or zero capabilities.

## Integration Points

It is included by IPsec control-plane, flow-steering, offload-object, RX/TX, stats, and mlx5e feature setup code. The helper `mlx5e_ipsec_sa2dev` and `mlx5e_ipsec_pol2dev` standardize access to the mlx5 core device from SA and policy entries.

## Risks

Bitfield-packed attributes are shared across multiple source files, so semantic drift can break hardware programming. The 24-bit metadata/object-id assumption is documented in the capability code and reflected in xarray lookup paths. Stub behavior when IPsec is not compiled must still leave callers with safe feature-disabled behavior.

## Test/Build Signals

Build should pass in both IPsec-enabled and disabled configurations. Runtime signals include capability bits matching advertised netdev features, xarray-backed SA lookup, flow-steering rules using these structures, and stats storage updating through the shared context.
