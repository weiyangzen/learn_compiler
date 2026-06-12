# Research: sources/linux/drivers/net/wan/farsync.c

## Purpose
`farsync.c` implements the PCI network driver for FarSite FarSync T-series WAN adapters. It exposes each card port as a generic HDLC network device, supports a driver-specific raw packet mode, and manages firmware download/control through private ioctls backed by the card shared-memory layout.

## Important APIs and Data Structures
The central private objects are `struct fst_card_info` and `struct fst_port_info`. The card object owns PCI mappings, IRQ state, DMA buffers, the card type/family, per-card locking, and up to four ports. Each port tracks its `net_device`, firmware port index, hardware interface, ring positions, running state, raw/generic HDLC mode, and a software TX queue.

The file defines the firmware-visible shared-memory structures `struct txdesc`, `struct rxdesc`, `struct cirbuff`, `struct port_cfg`, `struct su_config`, `struct su_status`, and `struct fst_shared`. Access goes through `FST_RDB/FST_RDW/FST_RDL` and `FST_WRB/FST_WRW/FST_WRL`, which convert shared-memory fields to offsets and use MMIO accessors.

Kernel-facing APIs include `pci_driver` probe/remove hooks, `net_device_ops`, generic HDLC callbacks (`hdlc->attach`, `hdlc->xmit`), private WAN ioctls, tasklets, IRQ handling, and PCI DMA setup for TXU-family boards.

## Control Flow
Module initialization registers `fst_driver`. `fst_add_one()` filters excluded PCI slots, enables the PCI device, requests regions, maps card memory/control windows, requests a shared IRQ, allocates HDLC devices for detected ports, resets the on-card CPU, initializes DMA if needed, registers each HDLC device, and allocates coherent DMA staging buffers for TXU cards.

Opening a port calls generic `hdlc_open()` unless the port is in FarSync raw mode, then `fst_openport()` configures RX/TX descriptors, raises RTS/DTR, sends `STARTPORT`, updates carrier from modem status, and wakes the queue. Closing stops the queue, lowers outputs, sends `STOPPORT`, closes generic HDLC when applicable, and drops the module reference.

Transmit starts in `fst_start_xmit()`: carrier and size are checked, the skb is queued on the per-port software ring, and a TX tasklet is scheduled. Bottom-half TX processing copies queued skbs into card buffers or TXU DMA staging buffers, starts DMA where applicable, updates firmware descriptors, and restarts the netdev queue when the queue depth falls below the low watermark. Receive processing is driven by card interrupts and bottom-half work: descriptors are inspected, errors update netdev stats, valid frames are copied/DMA-completed into skbs, classified as raw or HDLC, and passed to the network stack.

Private ioctls reset/release the card CPU, write firmware into mapped memory, gather configuration/status, and apply selected configuration. Generic WAN ioctls get/set sync serial interface parameters and delegate protocol operations to generic HDLC.

## Dependencies
The file depends on PCI, MMIO, coherent DMA, generic HDLC, Linux netdevice/skbuff APIs, tasklets, spinlocks, firmware-defined shared memory, and the public FarSync ioctl constants from `farsync.h`. It also relies on FarSite PCI IDs and PLX 9052/9054 register programming.

## Integration Points
Each hardware port becomes a registered HDLC network device with FarSync-specific `ndo_siocdevprivate` commands and generic `ndo_siocwandev` support. Firmware integration is through shared memory, mailbox commands, interrupt handshakes, descriptor rings, and card state values. PCI integration uses ID-table matching and per-device driver data. Network stack integration uses `hdlc_start_xmit()`, `hdlc_type_trans()`, `register_hdlc_device()`, and `netif_carrier_on/off()`.

## Risks
The driver has extensive hardware/firmware coupling: shared-memory structure layout, descriptor ownership bits, mailbox timing, and PLX DMA register sequences must match the card firmware exactly. Locking is split between IRQ, tasklet, and netdev paths; queue-depth thresholds and DMA-in-progress flags are important for avoiding double use of buffers. Firmware download ioctls write directly to the card memory window and depend on correct bounds checks.

Several visible source hazards would need build verification in this tree: an extra closing brace appears after `fst_process_tx_work_q()`, `fst_start_xmit()` contains a duplicated `if (skb->len > LEN_TX_BUFFER) {`, and these would be compile blockers if present in the active build input. Removal kills global tasklets from a per-card remove path, so multi-card teardown ordering is also delicate.

## Test and Build Signals
Build signals are `module_init(fst_init)`, `module_exit(fst_cleanup_module)`, `MODULE_DEVICE_TABLE(pci, fst_pci_dev_id)`, and the `fst` PCI driver registration. Functional test signals are PCI probe/remove, successful HDLC device registration per port, firmware reset/download/release via private ioctls, `FSTGETCONF` transition to `FST_RUNNING`, carrier changes from V.24/TE1 alarms, packet TX/RX stats, queue stop/wake behavior, and timeout recovery through `ABORTTX`.
