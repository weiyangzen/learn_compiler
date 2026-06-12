# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/lib/ipsec_fs_roce.c

## Purpose
Builds RoCE-specific IPsec flow steering for mlx5. It creates RX/TX flow tables that steer RoCE v2 UDP traffic into IPsec policy tables or RDMA IPsec namespaces, with special alias-table handling for multiport virtualization slave devices.

## Important APIs/Data Structures
Public APIs are `mlx5_ipsec_fs_roce_init()`, `mlx5_ipsec_fs_roce_cleanup()`, RX/TX create/destroy, RX flow table getter, and MPV support query. `struct mlx5_ipsec_fs` owns IPv4 RX, IPv6 RX, TX, and a devcom pointer. RX/TX state structures store flow groups/tables/rules, alias IDs/keys, goto-alias tables, and RDMA/NIC namespace tables. `struct mlx5_ipsec_miss` holds miss group/rule state.

## Control Flow
Init obtains RDMA RX/TX IPsec namespaces and records devcom. RX create builds a NIC flow table with a RoCE UDP destination-port group and miss group, creates RDMA target tables locally or MPV alias/goto tables on master/slave devices, then installs a RoCE rule and a default miss rule. TX create builds an RDMA TX table and group; non-MPV forwards directly to policy flow table, while MPV creates an alias to the peer policy table and matches `source_vhca_port` before forwarding to a goto-alias table. Destroy removes rules, groups, tables, and alias objects in reverse order.

## Dependencies
Depends on mlx5 flow steering core/commands, RDMA RX/TX IPsec namespaces, NIC kernel and egress IPsec namespaces, devcom peer iteration, multiport slave detection, cross-VHCA alias object commands, random access keys, and RoCE v2 UDP destination port constants.

## Integration Points
Used by mlx5 IPsec offload to connect RoCE traffic with NIC/RDMA IPsec policy tables. Devcom integrates slave devices with a master device in MPV mode. `mlx5_ipsec_fs_roce_ft_get()` exposes family-specific RX tables to other IPsec setup code.

## Risks
MPV setup requires both local and peer devices to support cross-VHCA flow table aliasing. Alias keys and IDs must be destroyed on every failure path. RX and TX destroy paths assume create partially initialized `ft` fields to decide whether cleanup is needed. Peer IPsec support is checked at runtime and can fail after devcom begin. Rule teardown order must respect table/group ownership.

## Test/Build Signals
Test non-MPV RX/TX creation for IPv4 and IPv6, MPV slave creation with a peer master, unsupported alias capabilities, missing peer IPsec, and failure injection at each table/group/rule/alias creation step. Runtime traffic tests should verify RoCE UDP dport matches, miss forwarding to default destination, TX policy forwarding, and cleanup after MPV events.
