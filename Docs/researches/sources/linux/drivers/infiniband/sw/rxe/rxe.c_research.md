# Research: sources/linux/drivers/infiniband/sw/rxe/rxe.c

## Purpose
`rxe.c` is the RXE module/device lifecycle core. It initializes device attributes, ports, object pools, mmap and multicast state, registers/unregisters RDMA link operations, creates RXE devices on netdevs, and releases per-device resources.

## Important APIs/Data Structures
Important functions include `rxe_dealloc`, `rxe_set_mtu`, `rxe_add`, `rxe_newlink`, `rxe_dellink`, `rxe_module_init`, and `rxe_module_exit`. Key structures are `struct rxe_dev`, `struct rxe_port`, `rdma_link_ops rxe_link_ops`, RXE object pools, multicast RB tree state, and optional `rxe_ib_dev_odp_ops`.

## Control Flow
Module init allocates the RXE workqueue, initializes namespace support, registers netdev notifiers, and registers the RDMA link type `rxe`. Creating a link rejects VLAN devices, prevents duplicate RXE devices on the same netdev, initializes networking, and delegates to `rxe_net_add`. Device addition initializes default device capabilities, derives GUID/GID seed from the netdev address or a random address, initializes one port and object pools, sets mmap/multicast locks, applies MTU, and registers the RDMA device. Module exit unregisters the link type and driver, exits networking and namespace support, and destroys the workqueue.

## Dependencies
The file depends on RDMA netlink/link operations, netdev helpers, address configuration helpers, RXE networking and namespace helpers, object pool code, RDMA core registration, and optional on-demand paging support.

## Integration Points
`rxe_link_ops` exposes RXE through RDMA link creation/deletion. `rxe_register_device` and `rxe_net_*` are implemented outside this file and complete IB core and networking integration. Device attributes set here shape all verbs caps reported by the RXE provider.

## Risks
Lifecycle ordering is important: workqueue, namespace, notifier, link registration, and netdev resources must unwind correctly. Duplicate netdev detection relies on RDMA device lookup. Attribute constants define ABI-visible capabilities, so accidental changes can expose unsupported features.

## Test/Build Signals
Build success for the module and runtime `rdma link add ... type rxe netdev ...` are primary signals. Tests should cover VLAN rejection, duplicate-device rejection, MTU changes, ODP-enabled and ODP-disabled builds, module load/unload, and clean object-pool teardown.
