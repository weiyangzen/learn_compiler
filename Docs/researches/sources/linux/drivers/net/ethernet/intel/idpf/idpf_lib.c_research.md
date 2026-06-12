# Research: sources/linux/drivers/net/ethernet/intel/idpf/idpf_lib.c

## Purpose
`idpf_lib.c` is the central IDPF lifecycle and netdev implementation file. It manages MSI-X allocation, mailbox interrupts, vport allocation/deallocation, netdev setup, queue bring-up and teardown, hard and soft reset recovery, MAC/promiscuous filtering, periodic mailbox/statistics/service work, SR-IOV configuration, DMA memory helpers, hwtstamp netdev operations, and `struct net_device_ops`.

## Important APIs/Data Structures
The file defines the static `idpf_netdev_ops` table and implements callbacks for open, stop, start transmit, feature validation, receive mode, MAC address changes, MTU changes, stats, feature toggles, Tx timeout, hwtstamp get/set, XDP, XDP transmit, and AF_XDP wakeup.

Core state flows through `struct idpf_adapter`, `struct idpf_vport`, `struct idpf_vport_config`, `struct idpf_q_vec_rsrc`, `struct idpf_vector_lifo`, `struct idpf_rss_data`, `struct idpf_mac_filter`, and `struct idpf_dma_mem`. Public helpers include interrupt allocation/release (`idpf_intr_req()`, `idpf_intr_rel()`), vector request/release (`idpf_req_rel_vector_indexes()`), delayed work handlers (`idpf_init_task()`, `idpf_statistics_task()`, `idpf_mbx_task()`, `idpf_service_task()`, `idpf_vc_event_task()`), soft reset (`idpf_initiate_soft_reset()`), SR-IOV (`idpf_sriov_configure()`), teardown (`idpf_deinit_task()`), DMA allocation/free, and header split helpers.

## Control Flow
Interrupt setup asks firmware for vector IDs, allocates PCI MSI-X vectors, partitions LAN and RDMA entries, builds a LIFO free-vector stack, requests the mailbox IRQ, and enables mailbox interrupts. Vport allocation asks firmware for maximum queues, creates the vport, initializes queue-register chunks, allocates RSS key/LUT state, records the vport in adapter arrays, and later configures/registers a netdev.

Netdev open calls `idpf_set_real_num_queues()` and `idpf_vport_open()`. Vport open allocates interrupts and queues, initializes queue IDs/registers, fills Rx buffers, initializes XDP RxQ metadata, enables interrupts, sends virtchnl messages to configure/map/enable queues and vport, restores feature state, configures RSS, and starts queues if link is up. Stop reverses this through disable-vport/queues, vector unmap, optional queue deletion, feature removal, interrupt/queue/XDP release, and state clearing.

Hard reset is driven through `idpf_vc_event_task()`. It detaches and closes netdevs, locks vport control, triggers or observes reset, tears down core virtchnl/mailbox state, waits for reset completion, reinitializes mailbox and virtchnl core, waits for init to rebuild vports, then reattaches/reopens netdevs and reinitializes IDC. Soft reset clones the vport structure, preallocates or recalculates new queue resources based on reset cause, stops or deletes queues, asks firmware to add queues, copies safe portions back, restores queue counts/RSS defaults, and reopens if the vport was up.

## Dependencies
This file depends on `idpf.h`, `idpf_virtchnl.h`, `idpf_ptp.h`, `xdp.h`, and `xsk.h`. It relies on Linux PCI, MSI-X, workqueue, RTNL, netdevice, DMA, u64 stats, XDP, AF_XDP, SR-IOV, and PTP hwtstamp APIs. Hardware-facing work is mediated by virtchnl helpers such as queue/vport enablement, RSS configuration, MAC/promiscuous filters, statistics retrieval, vector allocation, and reset register operations.

## Integration Points
`idpf_main.c` creates workqueues and schedules `idpf_vc_event_task()` for driver load. `idpf_ethtool.c` triggers soft resets and uses header split helpers from this file. `idpf_idc.c` is called during hard reset, MTU changes, vport deallocation, and post-reset recovery. `idpf_ptp.c` is initialized/released from the lifecycle and used by hwtstamp operations. Tx/Rx datapath files consume queue resources initialized here.

## Risks
The file has high concurrency pressure: workqueues, RTNL, vport control mutexes, spinlocked filter lists, reset flags, and netdev callbacks all interact. Soft reset intentionally copies only part of `struct idpf_vport`; struct layout changes around `link_up` can break this assumption. `idpf_del_all_flow_steer_filters()` visibly calls `kfree(f)` twice in this subset, which is a serious teardown risk. The source also shows a duplicated comment opener before `idpf_rx_init_buf_tail()`, harmless to behavior but a formatting signal. Interrupt release uses `kfree(free_irq(...))`, relying on the IRQ name allocation being returned by `free_irq()`.

## Test/Build Signals
Build signals include successful compilation of `idpf_netdev_ops`, no missing XDP/XSK/PTP symbols under config variations, and clean warnings around DMA/free paths. Runtime signals include probe-to-netdev registration, link up/down, open/stop cycles, MTU/channel/ring soft resets, hard reset recovery, SR-IOV enable/disable, MAC/promiscuous filter updates, RSS reconfiguration, periodic stats mailbox messages, and hwtstamp get/set behavior with and without PTP capability.
