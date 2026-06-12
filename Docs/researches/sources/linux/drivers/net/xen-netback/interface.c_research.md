# Research: sources/linux/drivers/net/xen-netback/interface.c

## Purpose
This file owns the Linux `net_device` side of the Xen network backend virtual interface. It allocates and registers backend VIF devices, handles host-to-guest transmit queuing through `ndo_start_xmit`, wires NAPI and event-channel interrupt handlers, and connects or disconnects data/control rings once xenbus negotiation has supplied grant references and event channels.

## Important APIs/Data Structures
The exported backend lifecycle APIs are `xenvif_alloc`, `xenvif_free`, `xenvif_init_queue`, `xenvif_deinit_queue`, `xenvif_connect_data`, `xenvif_disconnect_data`, `xenvif_connect_ctrl`, `xenvif_disconnect_ctrl`, `xenvif_carrier_on`, and `xenvif_carrier_off`. `xenvif_skb_zerocopy_prepare` and `xenvif_skb_zerocopy_complete` coordinate the zero-copy inflight counter with the deallocation thread.

The primary data structures are `struct xenvif`, `struct xenvif_queue`, the Linux `struct net_device`, per-queue NAPI state, shared Xen TX/RX/control rings, event-channel IRQ numbers, wait queues, credit timers, multicast lists, and pending grant bookkeeping initialized by `xenvif_init_queue`.

## Control Flow
`xenvif_alloc` creates an Ethernet netdev named `vif<domid>.<handle>`, installs `xenvif_netdev_ops` and `xenvif_ethtool_ops`, enables default scatter/gso/checksum features, sets a dummy MAC, and registers the device. `xenvif_start_xmit` selects a queue from the skb mapping or hash state, validates that the backend is connected and schedulable, optionally enforces frontend multicast filtering, stamps an expiry time for the guest RX queue, clears unsupported hash metadata, queues the skb with `xenvif_rx_queue_tail`, and wakes the per-queue guest-RX kthread.

`xenvif_connect_data` maps frontend TX/RX rings, initializes wait queues and NAPI, starts the guest RX and deallocation kthreads, binds either split or shared event-channel IRQ handlers, and leaves IRQs disabled until carrier-up. `xenvif_up` enables NAPI and event channels; `xenvif_down` disables IRQs/NAPI and cancels credit timers. Disconnect paths stop kthreads, delete NAPI, unbind IRQs, unmap rings, free multicast state, and eventually free queue grant pages.

## Dependencies
The implementation depends on `common.h` for VIF/queue definitions and backend helpers, Linux networking core APIs, NAPI, ethtool, rtnetlink, timers, kthreads, vmalloc, skb queues, Xen event channels, grant-table ring mapping through xenbus helpers, and Xen balloon page allocation.

## Integration Points
`xenbus.c` calls the allocation and connection APIs after reading XenStore. `netback.c` supplies `xenvif_tx_action`, control IRQ processing, ring mapping helpers, multicast helpers, and TX credit callbacks. `rx.c` supplies `xenvif_rx_queue_tail`, guest-RX work detection, and the guest-RX kthread. The Linux networking stack enters through `net_device_ops`, ethtool enters through stats callbacks, and Xen event channels enter through the TX/RX/common interrupt handlers.

## Risks
The file crosses several concurrency domains: NAPI softirq, event-channel IRQs with late EOI, kthreads, rtnl-protected carrier transitions, and netdev transmit callbacks. Incorrect teardown ordering can leave active handlers touching unmapped rings or freed queues, so disconnect first stops kthreads/NAPI/IRQs before unmapping. Queue count is read locklessly in transmit/stat paths, making the `num_queues = 0` plus `synchronize_net()` pattern in xenbus teardown important. The duplicated `num_queues < 1` and `vif->num_queues = 0` lines look harmless but are clear audit markers.

## Test/Build Signals
Build coverage comes from the Xen netback module and requires the common backend structures and Xen grant/event APIs. Runtime signals include successful `vif*` netdev registration, carrier transitions on xenbus connect/disconnect, per-queue IRQ binding, ethtool stats aggregation, `tx_dropped` growth when queues are absent or unschedulable, and clean module unload with no stuck dealloc kthread waiting on `inflight_packets`.
