# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/ipoib/ipoib.c

## Purpose
`ipoib.c` implements mlx5 enhanced IPoIB parent netdevice support, including profile initialization, underlay QP/TIS lifecycle, RX flow steering, netdevice operations, RDMA netdev callbacks, and allocation parameters for RDMA core.

## Important APIs/Data Structures
The main private structure is `struct mlx5i_priv` from `ipoib.h`, paired with embedded `struct mlx5e_priv`. Public functions include `mlx5i_init()`, `mlx5i_cleanup()`, `mlx5i_get_stats()`, `mlx5i_parent_get()`, `mlx5i_parent_put()`, `mlx5i_init_underlay_qp()`, `mlx5i_uninit_underlay_qp()`, `mlx5i_create_underlay_qp()`, `mlx5i_destroy_underlay_qp()`, `mlx5i_update_nic_rx()`, `mlx5i_create_tis()`, `mlx5i_get_tisn()`, `mlx5i_dev_init()`, `mlx5i_dev_cleanup()`, hardware timestamp get/set wrappers, and exported `mlx5_rdma_rn_get_params()`.

`mlx5i_nic_profile` plugs IPoIB into mlx5e profile callbacks for init, cleanup, TX/RX resource setup, stats groups, RX handlers, and TIS lookup.

## Control Flow
RDMA core asks `mlx5_rdma_rn_get_params()` for allocation parameters after capability checks. `mlx5_rdma_setup_rn()` initializes parent or child private state, creates parent-only shared resources and QPN hash table, initializes mlx5e private state, runs the selected profile init, attaches the netdevice, and installs RDMA netdev callbacks.

Parent profile init builds mlx5e NIC params and overrides them for IPoIB: linked-list RQ, default RQ size, no packet merge, IPoIB hard MTU overhead, and no RX CQE compression. TX init creates an underlay UD QP and a TIS bound to that QPN. RX init creates flow steering, queue counters, drop RQ, RX resources, ARFS/TTC tables, and ethtool steering.

Opening the netdev transitions the underlay QP through INIT/RTR/RTS, adds the QPN to RX underlay flow steering, opens channels, refreshes TIRs, and activates channels. Closing reverses that sequence.

## Dependencies
The file depends on RDMA netdev and IB verbs types, mlx5e core/profile/channel/RX resource helpers, mlx5 flow steering namespace APIs, multicast attach/detach commands, timestamp helpers, and IPoIB TX code declared in `ipoib.h`.

## Integration Points
The RDMA netdev layer calls the allocation and setup hooks. Netdevice ops call open/close/MTU/stats/timestamp functions. Flow steering integrates through kernel namespace tables and RX underlay QPN attach/remove. PKey child support reuses parent helpers and is selected when `mlx5_is_sub_interface()` sees existing mdev resources.

## Risks
QP state transitions must unwind to error/reset on failure. Parent/child detection depends on `mdev->mlx5e_res.hw_objs.pdn`. Parent cleanup must free the QPN hash table and mdev resources only for non-child interfaces. Stats are manually aggregated across channels and traffic classes.

## Test/Build Signals
Runtime signals include IPoIB netdevice creation, open/close, MTU changes, multicast attach/detach, underlay QP/TIS command failures, RX steering creation errors, and RDMA netdev allocation through `mlx5_rdma_rn_get_params()`.
