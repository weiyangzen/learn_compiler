# Research: sources/linux/drivers/net/ethernet/freescale/dpaa2/dpaa2-eth.c

## Purpose

`dpaa2-eth.c` is the main DPAA2 Ethernet netdevice driver for Management Complex `dpni` objects. It registers the FSL MC driver, creates and registers the Linux `net_device`, binds DPNI resources to buffer pools, DPIO channels, frame queues, and DPCON notification objects, and implements the hot datapath for RX, TX, TX confirmation, XDP, AF_XDP wakeup integration, timestamping, MTU changes, VLAN/MAC filtering, traffic classes, and basic TC offloads.

The file also owns shared exported globals used by timestamping support: `struct ptp_qoriq *dpaa2_ptp`.

## Important APIs and Data Structures

- `dpaa2_eth_probe()` and `dpaa2_eth_remove()` are the device lifecycle entry points installed in `dpaa2_eth_driver`.
- `dpaa2_eth_ops` supplies the `net_device_ops`: open, stop, xmit, stats, RX mode, feature changes, ioctl, MTU, BPF/XDP, XDP xmit, AF_XDP wakeup, TC setup, VLAN add/delete, and hardware timestamp get/set.
- `struct dpaa2_eth_priv` is the central private state from `dpaa2-eth.h`; this file fills DPNI attributes, MC portal handles, channels, frame queues, buffer pools, per-CPU stats, XDP state, MAC attachment, timestamping state, devlink state, and enqueue mode callbacks.
- `struct dpaa2_eth_channel` represents an affine DPIO/DPCON/NAPI processing channel.
- `struct dpaa2_eth_fq` represents RX, TX confirmation, or RX error frame queues and stores the consume callback used by `dpaa2_eth_consume_frames()`.
- Frame descriptor helpers from `<soc/fsl/dpaa2-fd.h>` and software annotation `struct dpaa2_eth_swa` are used to encode skb, XDP, AF_XDP, SG, and TSO ownership in buffers until TX confirmation.
- Exported helpers include `dpaa2_iova_to_virt()`, `dpaa2_eth_rx()`, `dpaa2_eth_receive_skb()`, `dpaa2_eth_alloc_skb()`, `dpaa2_eth_recycle_buf()`, `dpaa2_eth_xdp_enqueue()`, `dpaa2_eth_free_tx_fd()`, `dpaa2_eth_allocate_dpbp()`, `dpaa2_eth_free_dpbp()`, `dpaa2_eth_sgt_get()`, `dpaa2_eth_sgt_recycle()`, and RX classification helpers.

## Control Flow

Probe allocates an Ethernet netdevice, records private state, creates a PTP workqueue, obtains an MC portal, opens and configures DPNI, allocates DPIO/DPCON channels, constructs frame queues, allocates a default DPBP buffer pool, binds the DPNI to pools and queue destinations, adds NAPI contexts, allocates per-CPU state and SGT caches, initializes netdevice features, configures checksum offload, allocates DPIO stores, optionally enables DCB, connects a DPMAC endpoint, configures IRQs or a polling thread, sets up devlink, registers the netdevice, and registers devlink/debugfs surfaces.

Open seeds buffer pools, stops TX/carrier for non-phylink-backed links until link notification, enables NAPI, enables the DPNI, and starts the MAC when a PHY/backplane MAC is present. Stop stops the MAC or queues, waits for egress and ingress queues to drain, disables the DPNI, disables NAPI, drains buffer pools, and drains the SG table cache.

RX dequeue is notification-driven. `dpaa2_eth_cdan_cb()` schedules NAPI; `dpaa2_eth_poll()` pulls frames into a store; `dpaa2_eth_consume_frames()` dispatches each FD through its FQ consume callback. Normal RX maps IOVA to CPU virtual address, syncs DMA, optionally runs XDP for single-buffer frames, builds linear or fragmented skbs, validates checksum status, applies RX timestamps, records queue/statistics, and batches skbs on the channel RX list. Error RX builds an skb only for devlink trap reporting, then consumes it and counts errors.

TX starts in `dpaa2_eth_tx()`, which marks per-skb timestamping intent in `skb->cb[0]`. One-step PTP Sync packets are serialized through `tx_onestep_tstamp` work and `onestep_tstamp_lock`; other packets call `__dpaa2_eth_tx()` directly. The TX builder chooses GSO/TSO SG descriptors, skb SG descriptors, a one-entry SG workaround for insufficient headroom, or a single-buffer FD. It enqueues with either QDID or FQID-based firmware APIs, retries transient portal busy responses, and relies on TX confirmation FQs to unmap DMA and free skbs or XDP frames.

Setup/configuration paths configure buffer layouts, RX/TX/confirmation queues, RX hash and flow steering keys, VLAN PCP QoS, pause support, taildrop, MAC addresses, multicast/unicast filters, checksum offloads, timestamping, XDP headroom/MFL changes, mqprio, and TBF shaping.

## Dependencies

The file depends on Linux netdevice, NAPI, DMA mapping, IOMMU, XDP, AF_XDP, BPF, phylink, PTP, devlink, kthread, and module infrastructure. Hardware control is through MC/FSL APIs: `dpni_*`, `dpbp_*`, `dpcon_*`, `fsl_mc_*`, `dpaa2_io_*`, and frame descriptor helpers. It includes local headers for DPNI commands, tracepoints, debugfs, devlink declarations from the header, and MAC support through `dpaa2-mac.h`.

## Integration Points

- `dpaa2_ethtool_ops` from `dpaa2-ethtool.c` is attached during netdevice initialization.
- `dpaa2_mac_*` functions are used to connect, start, stop, and disconnect DPMAC/phylink endpoints.
- `dpaa2_ptp` and timestamp state integrate with `dpaa2-ptp.c` and ethtool timestamp reporting.
- Devlink helpers declared in `dpaa2-eth.h` are called during probe/remove and RX error trap handling.
- XDP and AF_XDP code paths integrate with kernel BPF APIs and with functions implemented outside this file (`dpaa2_xsk_*` declarations are in the header).
- TC setup exposes mqprio and TBF offload to the traffic-control stack.
- The FSL MC bus binds this driver to `dpni` objects through `MODULE_DEVICE_TABLE(fslmc, ...)`.

## Risks

- DMA mapping, IOVA conversion, and software annotation layout must stay synchronized; a mismatch can leak buffers, corrupt skb metadata, or double-free DMA resources.
- Stop/remove ordering is delicate because DPNI disable, queue draining, NAPI disable, buffer-pool draining, and TX confirmation cleanup race with hardware and IRQ callbacks.
- One-step timestamping mutates packet fields and hardware register state under a serialized workqueue path; missing confirmation or TX failure cleanup can hold `onestep_tstamp_lock`.
- RX classification and hashing behavior depends on DPNI API version, masking support, shared FS options, and queue count.
- XDP changes require closing/reopening the netdevice to reconfigure buffer layout and maximum frame length; stale buffers with old headroom would be unsafe.
- Endpoint-change IRQs can connect/disconnect MAC devices at runtime and must respect `mac_lock` assumptions.

## Test and Build Signals

- Build coverage comes from compiling the DPAA2 Ethernet driver with the corresponding FSL MC, DPNI, DPMAC, DPIO, XDP, phylink, devlink, and optional DCB/debugfs configurations.
- Runtime smoke signals include successful `fsl_mc_driver_register()`, `register_netdev()`, DPNI/DPIO/DPBP allocation, DPNI API version acceptance, and link interrupt or fallback polling setup.
- Datapath validation should exercise RX/TX, TX confirmation, SG, GSO/TSO, checksum offload toggles, VLAN filters, MAC filtering modes, MTU changes, XDP attach/detach, XDP redirect/xmit, AF_XDP zero-copy where supported, pause settings, mqprio/TBF offloads, and hardware timestamping.
- Error-path signals include no DMA mapping leaks, no WARNs from invalid FD/SWA types, queue drain completion on interface down, and correct devlink trap reports for RX error frames.
