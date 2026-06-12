# Research: sources/linux/drivers/net/ethernet/freescale/enetc/enetc.c

## Purpose
This file implements the common ENETC netdev core shared by PF, VF, and newer ENETC revisions. It handles PCI resource setup, SI capability discovery, DMA ring allocation, TX/RX descriptor programming, NAPI and MSI-X interrupt handling, XDP, timestamping, VLAN/RSS features, traffic-class queue setup, and common open/close lifecycle.

## Important APIs/data structures
Exported functions include `enetc_port_mac_rd()`, `enetc_port_mac_wr()`, `enetc_add_mac_addr_ht_filter()`, `enetc_reset_mac_addr_filter()`, `enetc_xmit()`, `enetc_xdp_xmit()`, `enetc_get_si_caps()`, `enetc_configure_si()`, `enetc_init_si_rings_params()`, `enetc_alloc_si_resources()`, `enetc_free_si_resources()`, `enetc_open()`, `enetc_close()`, `enetc_start()`, `enetc_stop()`, `enetc_setup_tc_mqprio()`, `enetc_reset_tc_mqprio()`, `enetc_setup_bpf()`, `enetc_get_stats()`, `enetc_set_features()`, `enetc_hwtstamp_set()`, `enetc_hwtstamp_get()`, `enetc_ioctl()`, `enetc_alloc_msix()`, `enetc_free_msix()`, `enetc_pci_probe()`, `enetc_pci_remove()`, and `enetc_get_driver_data()`.

Central structures are defined in `enetc.h`: `struct enetc_si`, `struct enetc_ndev_priv`, `struct enetc_bdr`, `struct enetc_bdr_resource`, `struct enetc_tx_swbd`, `struct enetc_rx_swbd`, and `struct enetc_int_vector`.

## Control flow
PCI probe resets and enables the device, configures DMA, requests BARs, allocates an aligned `struct enetc_si`, maps MMIO, discovers errata, and leaves PF/VF-specific code to finish netdev setup. Driver-data lookup maps revision/device ID pairs to capabilities such as sysclk, maximum fragments, checksum support, and ethtool ops.

Open enables the reference clock, requests MSI-X IRQs, connects phylink, allocates TX/RX resources, assigns resources to rings, programs BDRs, and starts interrupts and queues. Close stops queues, disables rings and interrupts, disconnects phylink, frees DMA buffers, detaches resources, frees IRQs, and disables the clock.

Transmit flow starts in `enetc_xmit()`, marks timestamp requirements, parses PTP for one-step Sync packets, then maps normal skb, software TSO, hardware LSO, VLAN extension descriptors, checksum offload descriptors, and timestamp descriptors. NAPI TX cleanup unmaps DMA, returns XDP frames, timestamps completed skbs, wakes stopped queues, and updates ring stats.

Receive flow refills pages, reads completed descriptors, handles errors, builds skbs or XDP buffers, applies RX checksum/VLAN/timestamp offloads, passes packets to GRO, and recycles or flips pages. XDP flow handles DROP, PASS, TX, and REDIRECT, including page ownership transfer and XDP TX recycling.

## Dependencies
This file depends on Linux networking, DMA, PCI, phylink, BPF/XDP, NAPI, DIM, timestamping, TCP/UDP/IP checksum, and PTP classification APIs. It depends on `enetc.h`, `enetc_hw.h`, and `enetc4_hw.h` for register and descriptor definitions.

## Integration points
PF/VF/v4-specific drivers call the exported common functions for probe/remove, queue setup, feature changes, open/close, xmit, XDP, ethtool timestamp handling, and MSI-X allocation. The Makefile builds this into `fsl-enetc-core.o`, which is selected by ENETC PF, VF, and v4 drivers.

## Risks
Descriptor ownership, DMA unmap length, and page recycling are high-risk areas. XDP_TX uses RX-owned bidirectional pages and must scrub RX software descriptors after ownership transfer. Timestamp reconfiguration changes RX descriptor extension layout and therefore restarts rings. One-step TX timestamping serializes Sync packets with a bit lock and workqueue; failure paths must not leave the lock set. ENETC v1 differs from v4 in descriptor index reset and register offsets. Several paths lock around MDIO/register access, so lock coverage is important.

## Test/build signals
Build signals include compiling `fsl-enetc-core.o` with XDP, phylink, DIM, PTP, and optional QoS support. Runtime signals include successful PCI probe/remove, netdev open/close, packet TX/RX, GSO/LSO, VLAN offloads, RSS enable/disable, hardware timestamp set/get, XDP program attach/detach and XDP_TX/REDIRECT, MSI-X interrupt delivery, NAPI completion, and queue reconfiguration through mqprio.
