# Research: sources/linux/drivers/net/ethernet/hisilicon/hns3/hns3_enet.c

## Purpose

`hns3_enet.c` is the main Linux netdev client for the Hisilicon HNS3 Ethernet driver. It registers the PCI driver and HNAE3 client, creates the `net_device`, manages TX/RX descriptor rings, handles interrupts and NAPI polling, implements netdev operations, and coordinates reset/open/close/channel-change flows with the lower HNAE3 accelerator engine operation table.

## Important APIs/data structures

- `hns3_pci_tbl`, `hns3_driver`, `hns3_init_module()`, and `hns3_exit_module()` bind supported Huawei PCI device IDs, register the HNAE3 KNIC client, register/unregister the PCI driver, and initialize debugfs.
- `hns3_nic_netdev_ops` wires kernel netdev entry points: open/stop, xmit, TX timeout, MAC address changes, ioctl/hwtstamp, feature changes, stats, TC offload, VLAN filters, VF controls, queue selection, and RFS acceleration when enabled.
- `client_ops` wires the HNAE3 client callbacks: `hns3_client_init()`, `hns3_client_uninit()`, `hns3_link_status_change()`, `hns3_reset_notify()`, and `hns3_process_hw_error()`.
- `hns3_nic_priv`, `hns3_enet_ring`, `hns3_enet_tqp_vector`, and ring groups come from `hns3_enet.h` and hold netdev-private state, TX/RX descriptors, per-ring stats, coalescing state, IRQ/NAPI vectors, and the HNAE3 handle.
- TX hot-path helpers include `hns3_nic_net_xmit()`, `hns3_nic_maybe_stop_tx()`, `hns3_fill_skb_desc()`, `hns3_handle_desc_filling()`, `hns3_tx_doorbell()`, `hns3_clean_tx_ring()`, and TX spare-buffer helpers.
- RX hot-path helpers include `hns3_clean_rx_ring()`, `hns3_handle_rx_bd()`, `hns3_alloc_skb()`, `hns3_add_frag()`, `hns3_handle_bdinfo()`, checksum/GRO/VLAN/timestamp helpers, and page reuse/page_pool helpers.
- Ring lifecycle APIs exported to ethtool and reset paths include `hns3_init_all_ring()`, `hns3_fini_ring()`, `hns3_nic_reset_all_ring()`, `hns3_set_channels()`, `hns3_external_lb_prepare()`, and `hns3_external_lb_restore()`.

## Control flow

Module load initializes the HNAE3 client descriptor, registers debugfs, registers the KNIC client, and then registers the PCI driver. PCI probe allocates an `hnae3_ae_dev`, stores it as PCI driver data, and hands it to `hnae3_register_ae_dev()`. The actual netdev instance is created later through `hns3_client_init()` when the HNAE3 core supplies a handle.

`hns3_client_init()` allocates a multiqueue Ethernet netdev, initializes private state, assigns the HNAE3 handle, initializes the MAC address, default features, ethtool ops, ring config, coalescing defaults, IRQ vectors, NAPI vector mappings, ring memory, CQ-period mode, PHY connection, optional CPU rmap, IRQs, client start, DCB/debugfs, state bits, and finally registers the netdev. Failure paths unwind in reverse order.

`ndo_open` checks reset/down state, configures real queue counts and TC queue mapping, resets all rings, clears the DOWN bit, enables NAPI/IRQs/TQPs, starts the AE device, restores priority-to-TC mapping, enables timer work, and configures XPS. `ndo_stop` sets DOWN, disables timer work, carrier, TX queues, TQPs, IRQs, and AE operation, then clears rings unless reset is already in progress.

TX starts in `hns3_nic_net_xmit()`: short frames are padded, descriptor availability and hardware limits are checked, SKB metadata is translated into TX descriptor fields, payload fragments are DMA mapped or represented through the TX spare bounce/SGL path, timestamps are requested if needed, the final descriptor is marked FE, BQL is updated, and TX push/memory/MMIO doorbell notification is issued. TX completion is handled during NAPI by `hns3_clean_tx_ring()`, which reclaims descriptors after hardware clears valid bits, unmaps/frees buffers, updates stats and BQL, and wakes stopped queues when enough ring space returns.

RX polling in `hns3_clean_rx_ring()` refills descriptors in batches, consumes valid RX descriptors into SKBs, handles multi-fragment packets and frag_list overflow, reuses or replaces pages, applies VLAN tags, RX timestamp, checksum state, hardware GRO metadata, RSS hash type, stats, and then passes the SKB to `napi_gro_receive()`. NAPI also updates adaptive DIM coalescing when polling completes and unmasks the vector IRQ.

Reset and channel-change flows are mediated by `hns3_reset_notify()`. DOWN/UP stop and reopen a running netdev around HNAE3 reset operations. INIT/UNINIT rebuild or tear down rings, vectors, IRQs, rmap, and client state. `hns3_set_channels()` performs a DOWN, UNINIT, AE channel change, INIT, and UP sequence, reverting to the previous queue count on failure.

## Dependencies

- Linux networking core: `net_device`, `net_device_ops`, NAPI, SKB/GSO/GRO/checksum APIs, VLAN APIs, BQL, TC flower/mqprio offload, RFS acceleration, page_pool, DIM, PHY timestamping, and PCI driver infrastructure.
- DMA and memory ordering APIs: coherent descriptor allocation, `dma_map_single/page/sg`, DMA sync helpers, `dma_wmb()`, `dma_rmb()`, `smp_load_acquire()`, and `smp_store_release()`.
- HNS3/HNAE3 shared contracts from `hnae3.h` and `hns3_enet.h`, especially `hnae3_handle`, `hnae3_ae_dev`, AE ops callbacks, queue objects, device capability bits, reset types, ring-chain mapping, and hardware register layout.
- Local tracepoints from `hns3_trace.h`, with `CREATE_TRACE_POINTS` defined here so this file owns tracepoint definitions.
- Debug/DCB functions declared in the header but implemented elsewhere: `hns3_dbg_*()` and optional `hns3_dcbnl_setup()`.

## Integration points

- The HNAE3 AE operation table is the main hardware abstraction boundary. This file calls ops for start/stop, reset, queue reset, ring-vector mapping, MAC/VLAN/promisc setup, PHY and timestamp controls, stats, TC flower, VF controls, channel changes, and hardware error handling.
- `hns3_ethtool.c` calls exported helpers for ring cleanup/init, channel changes, TX/RX ring cleanup in loopback tests, coalescing register writes, external loopback prepare/restore, and `hns3_nic_net_xmit()`.
- Netdev core calls the `hns3_nic_netdev_ops` methods and receives carrier/TX queue state changes from link-status callbacks and reset/open/close paths.
- Hardware integration occurs through TQP register writes, vector mask addresses, memory doorbell/push windows, descriptor DMA rings, and AE ring-chain vector mappings.
- Tracepoint consumers can observe TX descriptor, RX descriptor, TSO/GRO, and over-limit SKB events.

## Risks

- TX descriptor accounting is sensitive to SKB frag recursion, GSO header/MSS constraints, max BD count, and hardware maximum packet sizes. Incorrect accounting can cause ring corruption, DMA leaks, or dropped packets.
- Memory ordering is critical between descriptor writes, valid bits, doorbells, and completion cleanup. The acquire/release pairs in ring-space and reclaim logic must remain paired.
- RX page reuse mixes page_pool, page reference biasing, copybreak, and DMA sync behavior. Changes here can introduce use-after-free, stale DMA data, or page leaks.
- Reset/open/close/channel-change paths have complex partial initialization and rollback behavior. Missing an unwind step can leave NAPI, IRQs, vectors, or ring memory active after teardown.
- Hardware-version capability checks affect checksum offload, RX descriptor layout, TX push, GRO, VLAN behavior, and GRE/tunnel offload. Removing guards can break older devices.
- Loopback and selftest flows reuse normal rings while temporarily stopping the netdev; interaction with reset state is explicitly guarded and should stay so.

## Test/build signals

- Build coverage should include this driver object with `CONFIG_HNS3`, plus configurations with and without `CONFIG_RFS_ACCEL`, `CONFIG_HNS3_DCB`, `CONFIG_PCI_IOV`, VLAN support, page_pool, and PHY support.
- Runtime smoke signals include successful module load/unload, PCI probe/remove, netdev registration, interface open/stop, IRQ/NAPI activity, TX/RX traffic, carrier changes, and clean reset notifications.
- Functional signals include TSO/GSO/GRO, checksum offload, VLAN TX/RX/filtering, RSS hash reporting, TC flower/mqprio offload, SR-IOV VF controls, hwtstamp get/set, MTU changes, TX timeout reset handling, and ethtool channel changes.
- Stress signals should target ring full/empty transitions, multi-fragment and frag_list SKBs, RX refill allocation failures, page_pool disabled/enabled, reset during traffic, and channel/ringparam changes while the interface is running.
