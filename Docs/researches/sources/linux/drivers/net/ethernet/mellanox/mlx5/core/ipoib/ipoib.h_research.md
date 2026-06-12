# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.h

## Purpose
`ipoib.h` declares mlx5 enhanced IPoIB private structures, constants, profiles, netdevice helpers, underlay QP/TIS helpers, PKey child mapping helpers, and transmit WQE layout.

## Important APIs/Data Structures
Constants define IPoIB queue/class and header overheads: `MLX5I_MAX_NUM_TC`, `MLX5_IB_GRH_BYTES`, `MLX5_IPOIB_ENCAP_LEN`, `MLX5_IPOIB_PSEUDO_LEN`, and `MLX5_IPOIB_HARD_LEN`.

`struct mlx5i_priv` begins with `struct rdma_netdev`, stores underlay QPN, TIS number, subinterface state, child count, qkey, pkey index, QPN hash table, parent netdev, and flexible storage for `mlx5e_priv`. `struct mlx5i_tx_wqe` defines the IPoIB transmit WQE layout with datagram, pad, Ethernet, and data segments.

The header declares parent and child profile functions, underlay QP/TIS lifecycle functions, QPN hash mapping helpers, shared NDO helpers, timestamp operations, RX update, stats, TX path, and parent reference helpers.

## Control Flow
Callers use `mlx5i_epriv(netdev)` to locate the embedded mlx5e private area from an IPoIB netdev. TX code fetches WQEs through `MLX5I_SQ_FETCH_WQE()`. Parent and child setup paths call the declared lifecycle functions from `ipoib.c` and `ipoib_vlan.c`.

## Dependencies
The header is enabled under `CONFIG_MLX5_CORE_IPOIB` and depends on `linux/mlx5/fs.h`, mlx5e definitions in `en.h`, RDMA netdev types, and netdevice/ethtool structures.

## Integration Points
It is shared by parent IPoIB implementation, PKey child implementation, ethtool operations, and transmit code.

## Risks
`struct mlx5i_priv` requires `rdma_netdev` to remain first. The flexible `mlx5e_priv[]` area and `mlx5i_epriv()` macro assume allocation size and alignment are correct. Header overhead constants affect MTU and WQE sizing.

## Test/Build Signals
Compile coverage depends on `CONFIG_MLX5_CORE_IPOIB`. Runtime issues may appear as incorrect private pointer extraction, bad MTU bounds, QP/TIS creation failures, or TX WQE layout mismatches.
