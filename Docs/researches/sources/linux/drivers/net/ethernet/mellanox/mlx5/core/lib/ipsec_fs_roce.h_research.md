# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.h

## Purpose
Declares the mlx5 RoCE IPsec flow steering interface used to initialize state, create/destroy RX and TX RoCE IPsec tables, query RX tables, and check MPV support.

## Important APIs/Data Structures
The header declares opaque `struct mlx5_ipsec_fs` and APIs for RX/TX create/destroy, table lookup by address family, lifecycle init/cleanup, and `mlx5_ipsec_fs_is_mpv_roce_supported()`. It also includes `lib/devcom.h` because initialization receives a devcom component pointer for peer coordination.

## Control Flow
No runtime control flow is present. The API shape separates global RoCE IPsec state allocation from per-family RX and TX table creation.

## Dependencies
Depends on mlx5 flow table, flow namespace, flow destination, core device, and devcom component types supplied by included mlx5 headers.

## Integration Points
Included by mlx5 IPsec code that needs to route RoCE traffic through IPsec policy and RDMA namespaces. The devcom pointer lets implementation coordinate MPV master/slave aliasing.

## Risks
The API accepts nullable `struct mlx5_ipsec_fs *` in implementation, but callers should still treat a NULL init result as no RoCE IPsec support. RX create/destroy must use matching address families. TX destroy requires the same `mdev` role used for creation to clean MPV aliases correctly.

## Test/Build Signals
Compile IPsec consumers and verify family constants passed to RX APIs. Runtime coverage is through `ipsec_fs_roce.c`: init namespace discovery, MPV support query, per-family RX lifecycle, and TX lifecycle.
