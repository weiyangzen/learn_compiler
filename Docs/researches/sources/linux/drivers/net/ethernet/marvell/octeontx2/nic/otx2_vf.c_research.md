# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/nic/otx2_vf.c

## Purpose
`otx2_vf.c` is the PCI driver for OcteonTX2 RVU NIC virtual functions. It probes VF PCI IDs, sets up mailbox communication with PF/AF, registers the netdev, wires queue resources, features, PTP, IPsec, TC, devlink, DCB, AF_XDP bitmap state, and QoS.

## Important APIs/Data Structures
The file defines `otx2vf_driver`, `otx2vf_netdev_ops`, the VF PCI ID table, and mailbox work/interrupt handlers. Important functions include `otx2vf_probe()`, `otx2vf_remove()`, `otx2vf_open()`, `otx2vf_stop()`, `otx2vf_xmit()`, `otx2vf_set_rx_mode()`, `otx2vf_change_mtu()`, mailbox init/destroy/register helpers, and the reset task.

## Control Flow
Probe enables PCI, maps registers, allocates MSI-X vectors, initializes hardware ops, creates VF-to-PF mailbox channels, verifies mailbox readiness, attaches NPA/NIX resources, reallocates queue vectors, initializes LMTST/PTP/IPsec, configures netdev features, registers the netdev, initializes workqueues, flow/TC/devlink state, allocates AF_XDP queue bitmap, and initializes QoS. Remove reverses these steps, disabling pause/PFC, cancelling reset work, unregistering devlink/netdev, cleaning IPsec/PTP/MCAM/TC/QoS, detaching resources, disabling mailbox interrupts, freeing LMT and bitmap state, and freeing the netdev.

## Dependencies
The file depends on PCI, netdev, timestamping, mailbox infrastructure, `otx2_common.h`, register definitions, PTP helpers, CN10K/CN20K support, IPsec support, and QoS/TC helpers reached through common headers.

## Integration Points
`otx2vf_xmit()` calls `otx2_sq_append_skb()` from the TX/RX datapath. `.ndo_setup_tc` is `otx2_setup_tc()`, and feature changes route through `otx2_handle_ntuple_tc_features()`. The mailbox down/up handlers process AF/PF responses and link events. AF_XDP setup uses the bitmap later consumed by `otx2_xsk.c`. QoS initialization reserves extra transmit queues for HTB leaves.

## Risks
Probe has a long initialization chain with many unwind labels; missed cleanup can leak IRQs, mailbox mappings, LMT resources, netdevs, or bitmaps. Mailbox setup differs across OcteonTX2, CN10K, and CN20K. `otx2vf_xmit()` must maintain queue stop/wake correctness on SQ exhaustion. MTU changes restart a running interface and can expose resource reallocation failures.

## Test/Build Signals
Build signals include successful module compilation for the VF PCI driver and referenced CN10K/CN20K helpers. Runtime signals include PCI probe success, mailbox READY/MSIX/NPA/NIX responses, netdev registration, successful open/stop, TX under queue pressure, link-event processing, MTU changes, AF_XDP setup, and clean remove without IRQ or workqueue warnings.
