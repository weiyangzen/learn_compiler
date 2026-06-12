# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib_vlan.c

## Purpose
`ipoib_vlan.c` implements mlx5 IPoIB PKey child interface support and the parent QPN-to-netdevice hash table used to dispatch child traffic.

## Important APIs/Data Structures
`struct qpn_to_netdev` maps an underlay QPN to a netdevice. `struct mlx5i_pkey_qpn_ht` stores fixed hash buckets and a bottom-half spinlock. Public mapping helpers are `mlx5i_pkey_qpn_ht_init()`, `mlx5i_pkey_qpn_ht_cleanup()`, `mlx5i_pkey_add_qpn()`, `mlx5i_pkey_del_qpn()`, and `mlx5i_pkey_get_netdev()`.

The file defines child netdevice ops, PKey profile callbacks, and exports `mlx5i_pkey_get_profile()`.

## Control Flow
Parent interfaces allocate a QPN hash table. Child `ndo_init` obtains and references the parent netdev, validates RX queue compatibility, points to the parent hash table, and calls common `mlx5i_dev_init()` to program address and QPN mapping. Child cleanup drops the parent reference and removes the mapping.

Child open initializes the underlay QP, adds the child QPN to RX underlay steering, creates a child TIS, opens channels, refreshes RX, and activates channels. Close removes the RX underlay QPN, resets the QP, deactivates/closes channels, and destroys the TIS. Child profile TX init only creates the underlay QP; RX init/cleanup are no-ops because parent RX resources are shared.

## Dependencies
The file depends on `ipoib.h`, Linux hash helpers, netdevice parent/child relationships, mlx5e channel helpers, underlay QP/TIS helpers from `ipoib.c`, and mlx5 flow steering underlay QPN APIs.

## Integration Points
`mlx5_get_profile()` in `ipoib.c` selects this profile for subinterfaces. RX dispatch code can use `mlx5i_pkey_get_netdev()` to find the child netdevice by underlay QPN. Parent ethtool channel changes are blocked while child count is nonzero.

## Risks
Hash lookup in delete/get occurs outside the spinlock, while insertion/deletion modify the list under lock; the file comments indicate synchronization with NAPI, so users must respect expected contexts. Child devices rely on parent RX resources and parent lifetime references. Failure paths must destroy TIS, remove underlay QPN, and reset QP in the correct order.

## Test/Build Signals
Runtime signals include PKey child creation/destruction, QPN hash add/delete warnings, child open/close failures for QP/TIS/flow steering/channel operations, and parent channel-change rejection when children exist.
