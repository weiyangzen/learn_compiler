# Research: sources/linux/drivers/net/ethernet/ec_bhf.c

## Purpose

`ec_bhf.c` implements a PCI netdev driver for the EtherCAT master module in Beckhoff/CCAT FPGA hardware found in CX50xx industrial PCs. It exposes the EtherCAT interface as a Linux Ethernet netdev, discovers FPGA info blocks, configures RX/TX DMA windows, drives FIFO descriptors, and polls the hardware with a high-resolution timer.

## Important APIs/data structures

- `ec_bhf_probe()` handles PCI enable, 32-bit coherent DMA mask setup, BAR mapping, netdev allocation, info-block parsing, MAC address loading, and netdev registration.
- `struct ec_bhf_priv` stores the netdev, PCI device, BAR mappings, hrtimer, discovered sub-block MMIO offsets, TX/RX DMA channel IDs, descriptor buffers, descriptor indices, and byte counters.
- `struct rx_header`/`rx_desc` and `struct tx_header`/`tx_desc` define the packed hardware descriptor formats used inside coherent DMA windows.
- `struct bhf_dma` tracks both the raw coherent allocation and the aligned hardware-visible window programmed into the DMA channel registers.
- `ec_bhf_netdev_ops` wires `ndo_open`, `ndo_stop`, `ndo_start_xmit`, `ndo_get_stats64`, address validation, and MAC address setting.
- `polling_frequency` is a read-only module parameter controlling the hrtimer interval in nanoseconds.

## Control flow

Probe maps BAR 0 for FPGA/device registers and BAR 2 for DMA channel registers, then `ec_bhf_setup_offsets()` scans fixed-size info blocks until it finds `ETHERCAT_MASTER_ID`. It derives TX/RX DMA channel IDs and EC/MII/FIFO/MAC sub-block pointers, copies the MAC address from MII space, and registers the netdev with `IFF_NOARP`.

Open resets MAC/FIFO counters, allocates an aligned coherent RX DMA window, initializes RX descriptors into a linked list and posts them to the RX FIFO, allocates TX DMA memory, disables MAC filtering, marks all TX descriptors sent, starts the queue, and starts an hrtimer. The timer repeatedly processes RX descriptors with the receive flag set and TX queue wakeups for descriptors whose sent bit has returned. Transmit copies skb data into the current TX descriptor, fills the TX header for port 0, writes the FIFO TX register, advances the descriptor index, stops the queue if the next descriptor is still busy, updates byte counters, and frees the skb. Stop cancels the timer, resets hardware, disables TX, and frees both coherent DMA buffers.

## Dependencies

The file depends on Linux PCI, coherent DMA, netdevice, ethernet address helpers, skb helpers, hrtimer, module parameters, and MMIO accessors. It does not use the broader Linux PHY, phylink, or interrupt frameworks for runtime data movement; packet processing is timer-polled. Hardware dependencies are the CCAT info-block format, DMA channel window registers, FIFO register contract, and MAC/MII sub-block layouts.

## Integration points

PCI integration uses `ids[]`, `MODULE_DEVICE_TABLE()`, `struct pci_driver`, and `module_pci_driver()`. Network integration is through `net_device_ops`, `netif_start_queue()`, `netif_stop_queue()`, `netif_wake_queue()`, `netif_rx()`, `eth_type_trans()`, and rtnl link stats. Hardware integration is the info-block scan and the per-channel DMA/FIFO programming sequence. Users can tune polling with the `polling_frequency` module parameter.

## Risks

The driver copies packets into fixed-size descriptor payloads and does not check `skb->len` against `PKT_PAYLOAD_SIZE` in `ec_bhf_start_xmit()`, so oversized skb assumptions rely on netdev MTU defaults and upper-layer behavior. RX length arithmetic subtracts the RX header and CRC from a masked hardware length, so malformed descriptor lengths could underflow. The hrtimer can run very frequently by default, making timer cost and lockless shared TX index ordering important. DMA allocation aligns buffers by programming hardware-reported masks; incorrect mask interpretation can break descriptor visibility. Stats byte counters are plain `u64` fields updated without synchronization.

## Test/build signals

Build validation is successful compilation of the PCI driver with hrtimer and netdev support. Runtime signals include successful BAR mapping and info-block discovery, valid MAC address readout, open/stop without coherent DMA leaks, periodic RX delivery, TX queue stop/wake behavior when FIFO descriptors fill, accurate `ndo_get_stats64()` packet/error counters from MAC registers, module-parameter handling for polling interval, and clean remove after unregistering the netdev.
