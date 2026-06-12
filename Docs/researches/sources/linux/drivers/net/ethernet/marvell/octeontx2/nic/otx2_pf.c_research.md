# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_pf.c

## Purpose

`otx2_pf.c` is the Physical Function driver entry point and lifecycle coordinator for the RVU NIC. It owns PCI probe/remove, netdev operations, AF and VF mailbox handling, hardware resource initialization and teardown, queue interrupt/NAPI setup, SR-IOV support, link events, XDP, VF controls, timestamp configuration, feature toggles, reset handling, and integration with ethtool/devlink/tc/PTP/flow subsystems.

## Important APIs and Data Structures

The PCI driver `otx2_pf_driver` binds device ID `PCI_DEVID_OCTEONTX2_RVU_PF`. The netdev operations table `otx2_netdev_ops` provides open/stop, transmit, queue selection, MAC/MTU/rx-mode/feature changes, VF MAC/VLAN/trust/config operations, XDP setup/xmit, tc setup, stats, and hardware timestamp get/set.

Exported/shared APIs in this file include mailbox interrupt handlers, mailbox init/register/destroy helpers, `otx2_init_rsrc`, `otx2_open`, `otx2_stop`, queue memory allocation/free, NAPI disable, resource init/free, `otx2_set_real_num_queues`, `otx2_select_queue`, timestamp config get/set, MSI-X reallocation, and workqueue initialization.

Key state lives in `struct otx2_nic`: mailbox objects, `qset`, `hw`, VF config array, flow config, PTP, flags, QoS/PFC state, XDP program, AF_XDP bitmap, and workqueues.

## Control Flow

Probe enables the PCI device, requests regions, configures DMA, allocates the netdev and `struct otx2_nic`, sets initial queue counts, initializes RVU resources/mailboxes/MSI-X/LMTST, obtains the MAC address, initializes PTP, flow state, hardware capabilities, MACsec/IPsec, registers the netdev, initializes workqueues, ethtool, tc, devlink, SR-IOV config, link notifications, AF_XDP bitmap, DCB ops, and QoS state.

Open allocates queue memory, initializes NPA/NIX resources, sets up NAPI and queue/CQ interrupts, configures MTU, segmentation, RSS, IRQ coalescing, VLAN offload, timestamp state, QoS scheduler state, link state, DMAC filters, tc ingress police rules, enables packet IO, and programs RX mode.

Stop reverses the running state: carrier and queues are stopped, packet IO and RSS are disabled, interrupts and NAPI are synchronized and freed, refill work is cancelled, hardware resources are freed, queue state is reset, and queue memory is released.

Mailbox control flow covers PF-AF down responses, PF-AF up notifications, VF-PF message forwarding to AF, AF-to-VF up forwarding, VF link event work, and interrupt handlers. The code validates signatures, rewrites `pcifunc` for VF messages, and uses bounce-buffer tricks to avoid extra copies.

SR-IOV enable initializes PF-VF mailbox regions, mailbox interrupts, FLR work, FLR/ME interrupts, then enables VFs. Disable reverses those pieces.

Remove disables timestamping and pause/PFC state, cancels reset work, stops link notifications, unregisters devlink/netdev, cleans offloads and SR-IOV state, destroys PTP/MCAM/tc/QoS, syncs NDC, detaches resources, frees LMT/IRQ/mailbox/bitmap state, and frees the netdev.

## Dependencies

The file includes Linux PCI, interrupt, netdev, VLAN, IOMMU, BPF/XDP, page pool, and networking headers plus local headers `otx2_reg.h`, `otx2_common.h`, `otx2_txrx.h`, `otx2_struct.h`, `otx2_ptp.h`, `cn10k.h`, `qos.h`, `cn10k_ipsec.h`, and `otx2_xsk.h`. It depends on mailbox message definitions, RVU register macros, queue helpers, flow/tc/qos/ptp/ipsec/macsec modules, and CN20K/CN10K hardware operation indirection.

## Integration Points

This is the integration hub for the subset. It calls `otx2_mcam_flow_init` and flow helpers, `otx2_ptp_init/destroy`, `otx2_set_ethtool_ops`, `otx2_register_dl`, DCB/PFC functions, DMAC filter reinstall, RSS functions, tc setup/shutdown, QoS functions, MACsec/IPsec init/cleanup, XSK setup, and common mailbox/register helpers.

External kernel integration points are the PCI driver model, netdev core, NAPI, MSI-X, ethtool, devlink, tc, XDP, SR-IOV, hardware timestamping, and mailbox interrupt mechanisms.

## Risks

Lifecycle ordering is the main risk. Many subsystems assume mailbox and flow state exist, while open/stop paths assume queue memory and hardware resources are initialized in precise order. Error paths must unwind only initialized resources and must not double-free devm, qmem, IRQ, or mailbox mappings.

Mailbox forwarding is sensitive to message size, signature, `pcifunc`, bounce-buffer base restoration, and lock coverage. A mistake can corrupt VF/AF communication or leave VF mailbox interrupts unacknowledged.

Feature interactions are dense: XDP changes queue layout, PFC changes scheduler and queue selection, tc/QoS adds Tx queues, VLAN offload consumes default MCAM entries, timestamp state must survive reopen, and DMAC filters must be reinstalled. These interactions should be tested together, not only independently.

## Test and Build Signals

Build signals include PF driver compilation across CN10K/CN20K, DCB, MACsec, eswitch, XDP/AF_XDP, and PTP configurations. Runtime signals include successful PCI probe/remove, AF ready mailbox exchange, netdev register/open/stop/reopen, queue interrupts and NAPI traffic, ethtool operations, devlink registration, SR-IOV enable/disable and VF mailbox forwarding, link events, timestamp enable/disable, XDP attach/detach, VLAN/VF configuration, reset task recovery, and clean teardown without leaked IRQs or workqueues.
