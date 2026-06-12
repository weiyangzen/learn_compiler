# Research: sources/linux/drivers/infiniband/core/lag.c

## Purpose

`lag.c` selects the transmit slave netdevice for RoCE v2 address handles over bonded/LAG interfaces. It builds a minimal Ethernet/IP/UDP skb that reflects the address handle tuple, feeds it to the networking stack's transmit-slave selection, and returns a held slave device to the caller.

## Important APIs/Data Structures

- `rdma_lag_get_ah_roce_slave()` is the public lookup helper for RoCE address handles.
- `rdma_lag_put_ah_roce_slave()` releases the slave returned by the lookup helper.
- `rdma_build_skb()` constructs a synthetic packet header from `struct rdma_ah_attr`.
- `rdma_get_xmit_slave_udp()` calls `netdev_get_xmit_slave()` with the synthetic skb.
- Inputs rely on `struct ib_device`, `struct rdma_ah_attr`, `struct net_device`, GRH fields, RoCE DMAC, flow label, and SGID attributes.

## Control Flow

`rdma_lag_get_ah_roce_slave()` first rejects address handles that are not RoCE, not RoCE UDP encapsulated, or lack a flow label. It then reads the source GID's netdevice under RCU, takes a device reference, and checks whether that netdevice is a bond master. Non-bonded devices return NULL after dropping the master reference.

For bond masters, `rdma_get_xmit_slave_udp()` builds an skb with Ethernet, IPv4 or IPv6, and UDP headers. IPv4 is detected from v4-mapped IPv6 GIDs. The UDP source port is derived from the RDMA flow label and the destination port is the RoCE v2 UDP port. The skb's source and destination MACs come from the SGID L2 fields and AH RoCE DMAC. The code then calls `netdev_get_xmit_slave()`, optionally allowing all slaves when `RDMA_LAG_FLAGS_HASH_ALL_SLAVES` is set, takes a reference on the selected slave, frees the skb, and returns the slave.

## Dependencies

The file depends on RDMA verbs, GID cache helpers, RDMA LAG declarations, Linux skb/header helpers, IPv4/IPv6/UDP/Ethernet headers, bonding/LAG netdevice helpers, and RCU device reference handling.

## Integration Points

- RDMA providers or core paths that need an AH-specific RoCE transmit device call `rdma_lag_get_ah_roce_slave()` and later `rdma_lag_put_ah_roce_slave()`.
- The networking stack's bond hashing policy is reused through `netdev_get_xmit_slave()`.
- `rdma_read_gid_attr_ndev_rcu()` and `rdma_read_gid_l2_fields()` connect the selection to RDMA GID cache state.

## Risks

- The helper returns NULL for unsupported AHs and ERR_PTR values if reading the GID netdevice fails; callers must distinguish both cases.
- `rdma_get_xmit_slave_udp()` assumes `netdev_get_xmit_slave()` returns a valid slave before `dev_hold(slave)`.
- Header construction is only for hashing/selection, so mistakes in fields such as flow label, addresses, or MACs can choose the wrong slave without sending the skb.
- Callers must release non-NULL, non-error returned slaves through `rdma_lag_put_ah_roce_slave()`.

## Test/Build Signals

- Build requires RoCE, GID cache, and LAG/bonding-related netdevice APIs.
- Tests should cover non-RoCE AHs, RoCE v2 AHs without flow labels, non-bonded SGID netdevices, IPv4-mapped and IPv6 GIDs, allocation failure in skb creation, and slave reference put/get balance.
