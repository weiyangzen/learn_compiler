# Research: sources/linux/drivers/net/ethernet/dec/tulip/uli526x.c

## Purpose
`uli526x.c` is a standalone PCI Ethernet driver for ULi M5261/M5263 Tulip-like controllers. It implements device probe/remove, descriptor management, Tx/Rx, interrupt handling, media sensing, PHY access through two possible register paths, ethtool reporting, suspend/resume, and dynamic reset.

## Important APIs/Data Structures
The main private state is `struct uli526x_board_info`, which contains PHY operation callbacks, PCI/netdevice pointers, MMIO base, CR register shadows, coherent descriptor and Tx buffer pools, Tx/Rx descriptor pointers, counters, media state, PHY address, timer, statistics, SROM bytes, and reset flags.

`struct tx_desc` and `struct rx_desc` are four-word hardware descriptors with driver-side pointers to Tx buffers or Rx skbs and next-descriptor links. `struct uli_phy_ops` abstracts CR9 bit-banged PHY access versus CR10 register-based PHY access.

Key entry points are `uli526x_init_one()`, `uli526x_remove_one()`, `uli526x_open()`, `uli526x_stop()`, `uli526x_start_xmit()`, `uli526x_interrupt()`, `uli526x_timer()`, and ethtool callbacks.

## Control Flow
Probe allocates an etherdev, enables PCI, requests regions, allocates coherent descriptor and Tx buffer pools, chooses PHY access ops based on PCI ID, maps BAR0, reads SROM, derives MAC from SROM or ID table, registers the netdevice, and enables bus mastering.

Open initializes CR shadows and media defaults, calls `uli526x_init()`, requests IRQ, wakes the queue, and arms the one-second timer. `uli526x_init()` resets the MAC, scans PHY addresses, resets the PHY, configures advertised capability, initializes descriptor chains, writes CR6, sends the setup/filter frame, enables interrupts, and starts Tx/Rx.

Transmit stops the queue, validates packet size, disables NIC interrupts, copies skb data into the preallocated Tx buffer, marks the descriptor owned, issues DCR1 Tx polling, updates the timestamp, conditionally wakes the queue, restores interrupts, and consumes the skb. Interrupt handling disables interrupts, acknowledges CR5, handles fatal bus errors, receives packets, refills Rx buffers, frees completed Tx descriptors, and restores CR7.

The timer detects stalled Rx/Tx and CR8 conditions, performs dynamic reset when needed, monitors link state through PHY registers, updates carrier, senses speed/duplex in auto mode, and re-arms itself.

## Dependencies
The file depends on Linux PCI, netdevice, etherdevice, ethtool, timers, DMA mapping, spinlocks, skbuffs, bitops, and I/O accessors. It does not include `tulip.h`; it duplicates Tulip-like descriptor and CSR concepts locally.

## Integration Points
The `net_device_ops` connect the Linux networking stack to open/stop/transmit/filter operations. The PCI driver table is implied by the file's probe/remove and PM operations. Ettool reports driver info, link, WOL capability, and link ksettings. The timer and interrupt handler coordinate through `db->lock`, CR shadows, descriptor pointers, and reset flags.

## Risks
Tx copies every packet into a fixed coherent pool and rejects packets over `MAX_PACKET_SIZE`, so MTU assumptions matter. Rx buffer DMA mappings are created on allocation/reuse but `uli526x_free_rxbuffer()` frees skbs without visible DMA unmap in that function, making mapping lifetime sensitive to prior receive paths. PHY CR10 reads spin until a ready bit with no timeout. Many hardware constants are magic CR values. Dynamic reset runs from timer context under the spinlock and calls initialization code that performs delays and allocation/refill work.

## Test/Build Signals
Build signals include the local `net_device_ops`, ethtool ops, PM functions, and the use of `DRV_NAME` as `uli526x`. Runtime signals include probe MAC log, link up/down messages, Tx timeout reset messages, debug reset counters, and interrupt bus error diagnostics. Validation should cover both M5261 and M5263 PHY access paths, SROM-present and SROM-absent MAC reads, multicast filter frames, link auto/forced modes, Tx timeout reset, and suspend/resume.
