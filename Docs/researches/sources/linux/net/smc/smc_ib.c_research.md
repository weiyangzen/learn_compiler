# Research: sources/linux/net/smc/smc_ib.c

## Purpose

`smc_ib.c` implements the SMC-R interface to the RDMA/InfiniBand core. It registers SMC as an IB client, tracks RoCE devices and ports, creates queue pairs and completion queues, maps buffers to DMA and memory regions, determines GIDs/routes, reacts to device events, and provides netlink dumps for SMC-R devices.

## Important APIs/data structures

- Global device list: `smc_ib_devices` protected by `smc_ib_devices.mutex`.
- Local system identifier: `local_systemid`, initialized with random bytes and the first active RoCE MAC.
- QP state helpers: `smc_ib_modify_qp_init()`, `smc_ib_modify_qp_rtr()`, `smc_ib_modify_qp_rts()`, `smc_ib_modify_qp_error()`, and `smc_ib_ready_link()`.
- GID and routing APIs: `smc_ib_determine_gid()`, `smc_ib_find_route()`, `smc_ib_is_valid_local_systemid()`, and `smc_ib_port_active()`.
- Resource APIs: `smc_ib_setup_per_ibdev()`, `smc_ib_create_protection_domain()`, `smc_ib_create_queue_pair()`, `smc_ib_get_memory_region()`, and scatterlist map/sync/unmap helpers.
- Event hooks: `smc_ib_global_event_handler()`, `smc_ib_port_event_work()`, `smc_ib_qp_event_handler()`, `smc_ib_ndev_change()`, `smc_ib_add_dev()`, and `smc_ib_remove_dev()`.
- Netlink entry point: `smcr_nl_get_device()`.

## Control flow

Module setup calls `smc_ib_register_client()`, which initializes the local system id prefix and registers `smc_ib_client`. The RDMA core calls `smc_ib_add_dev()` for compatible IB CA devices. That allocates an `smc_ib_device`, inserts it in the global list, registers an IB event handler, discovers pnetids and netdev ifindexes for supported ports, and schedules port-event work.

Port work refreshes port attributes and MAC addresses. If a port becomes inactive, it marks the port going away and calls `smcr_port_err()` to drive link failover. If a port becomes active, it clears the going-away bit, calls `smcr_port_add()` to consider alternate-link setup, and checks existing link GIDs.

When core creates a link, it uses this file to set up per-device CQs, allocate PD/QP, move the QP through INIT and RTR, post receive WRs, and for server links enter RTS. Buffer code maps SMC buffers with `ib_dma_map_sg()`, allocates MRs with `ib_alloc_mr()`, maps SG entries into MRs, and provides CPU/device DMA sync helpers.

On device removal, `smc_ib_remove_dev()` removes the device from discovery, terminates affected SMC-R groups, destroys per-device CQs, unregisters the event handler, cancels work, and frees the device wrapper.

## Dependencies

This file depends on RDMA verbs/cache APIs, neighbor and IPv4 route lookup, VLAN/netdevice helpers, workqueues, scatterlists, wait queues, `smc_pnet.h`, `smc_core.h`, `smc_wr.h`, `smc.h`, and `smc_netlink.h`.

## Integration points

- `smc_core.c` calls the resource, GID, DMA, QP, and termination support APIs.
- `smc_llc.c` calls `smc_ib_modify_qp_rts()` during alternate-link confirmation.
- `smc_pnet` discovery supplies pnetids for device/port selection.
- `smc_wr` supplies CQ handlers and per-device WR registration.
- Generic netlink exposes device data through `SMC_NETLINK_GET_DEV_SMCR`.

## Risks

- RDMA event handlers can run in IRQ context and therefore defer sleeping work to `port_event_work`.
- Device removal must wait for link counts to drop; missed refcount updates can hang removal or free live devices.
- `smc_ib_ndev_change()` calls `dev_put(lndev)` without checking NULL in the visible code path, so correctness depends on `ib_device_get_netdev()` behavior.
- GID selection for SMCv2 depends on VLAN, RoCE UDP encapsulation, IPv4-mapped GIDs, subnet match, and route lookup; mis-selection can produce unreachable links.
- DMA mapping assumes protocol-compatible SG mapping and explicitly fails if mapping does not match expected entries.

## Test/build signals

- Build with RDMA core and RoCE support; include s390 builds for PCI metadata differences through `smc_set_pci_values()`.
- Device discovery tests should validate pnetid assignment, netdev ifindex updates, and netlink device dump output.
- Link tests should cover QP INIT/RTR/RTS transitions, server/client differences, and gateway MAC handling for SMCv2.
- Fault tests should cover port down/up, GID change, QP fatal/access events, and IB device removal while connections exist.
