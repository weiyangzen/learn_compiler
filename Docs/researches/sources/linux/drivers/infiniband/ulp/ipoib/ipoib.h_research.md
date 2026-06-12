# Research: sources/linux/drivers/infiniband/ulp/ipoib/ipoib.h

## Purpose
`ipoib.h` is the private contract for the IP-over-InfiniBand driver. It defines wire header sizes, queue limits, state flags, private objects, and cross-file function prototypes used by the UD datapath, optional connected mode, multicast/path resolution, VLAN child interfaces, netlink, ethtool, debugfs, and RDMA transport setup.

## Important APIs and Data Structures
The central structure is `struct ipoib_dev_priv`, reached through `ipoib_priv()`. It owns device flags, locks, NAPI instances, path and multicast trees, neighbor hash state, work items, IB resources (`ib_device`, PD, CQs, QP, P_Key, Q_Key, GID/LID), UD RX/TX rings, optional CM state, child-interface linkage, ethtool settings, and lower `rdma_netdev` operations. `struct ipoib_mcast`, `struct ipoib_path`, and `struct ipoib_neigh` model multicast groups, SA path records/AHs, and cached L2 destinations. `struct ipoib_ah` wraps an RDMA address handle with deferred destruction via `kref`. The connected-mode block adds `struct ipoib_cm_dev_priv`, `struct ipoib_cm_rx`, `struct ipoib_cm_tx`, `struct ipoib_cm_rx_buf`, and `struct ipoib_cm_data`.

Important inline helpers include `skb_add_pseudo_hdr()`, `ipoib_build_sge()`, `ipoib_cm_enabled()`, `ipoib_cm_has_srq()`, `ipoib_cm_max_mtu()`, and `IPOIB_QPN()`. The header also exposes lifecycle APIs such as `ipoib_open()`, `ipoib_ib_dev_open()`, `ipoib_ib_dev_down()`, `ipoib_transport_dev_init()`, `ipoib_mcast_send()`, `ipoib_vlan_add()`, and `ipoib_get_link_ops()`.

## Control Flow
The header itself does not run control flow, but it defines the control planes used by the implementation. Netdev setup calls into init/open/stop functions, which allocate transport resources, arm NAPI, join multicast groups, and later tear everything down. TX paths use neighbor/path/multicast state to select UD or CM send functions. RX completions dispatch on work request ID bits (`IPOIB_OP_RECV`, `IPOIB_OP_CM`) to UD or CM handlers. Event and flush work use `enum ipoib_flush_level` to distinguish light multicast/path refresh from normal device down/up and heavy P_Key reinitialization.

## Dependencies
The header depends on Linux networking (`net_device`, `sk_buff`, NAPI, neighbor tables, qdisc helpers, mutex/workqueue/list/rbtree primitives) and RDMA core APIs (`ib_verbs`, `ib_pack`, `ib_sa`). Conditional sections depend on `CONFIG_INFINIBAND_IPOIB_CM`, `CONFIG_INFINIBAND_IPOIB_DEBUG`, and `CONFIG_INFINIBAND_IPOIB_DEBUG_DATA`.

## Integration Points
`ipoib.h` is included by every listed IPOIB source file. It bridges the generic Linux netdev interface to RDMA netdev callbacks (`rdma_netdev`) and IB resources. Its prototypes tie together debugfs iterators, multicast joins, SA path lookup, VLAN child creation, rtnetlink link ops, ethtool setup, and IB async event handling.

## Risks
Most risk comes from shared mutable state and conditional configuration. Lock ordering is explicitly documented: netdev TX lock protects the fast path, while `priv->lock` protects other state and nests inside TX lock. Misusing CM stubs when `CONFIG_INFINIBAND_IPOIB_CM` is disabled, using stale AHs, or manipulating path/multicast/neighbor lists outside the expected locks can create use-after-free, queue stalls, or packet drops.

## Test and Build Signals
Build coverage should include IPOIB with and without connected mode, debugfs, and debug-data options. Compile failures here usually indicate cross-file API drift because almost all IPOIB files include this header. Runtime signals include interface open/close, multicast join, path resolution, UD send/receive, CM mode switching, VLAN child creation, and event-triggered flushes.
