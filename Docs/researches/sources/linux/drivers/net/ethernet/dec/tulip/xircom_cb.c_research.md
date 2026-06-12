# Research: sources/linux/drivers/net/ethernet/dec/tulip/xircom_cb.c

## Purpose
`xircom_cb.c` is a standalone driver for Tulip-like Xircom CardBus Ethernet adapters. It manages a small fixed descriptor set in coherent buffers, initializes CardBus/PCI resources, reads the MAC address from the card's boot ROM tuples, handles link/Tx/Rx interrupts, and controls the transmitter/receiver through Tulip-style CSRs.

## Important APIs/Data Structures
`struct xircom_private` stores coherent Rx and Tx descriptor/buffer pages, DMA handles, pending Tx skbs for four descriptors, MMIO base, open state, current Tx descriptor index, spinlock, PCI device, and netdevice pointer.

The driver uses local CSR offsets `CSR0` through `CSR16`, CardBus power-management offset `PCI_POWERMGMT`, `NUMDESCRIPTORS` set to 4, and `bufferoffsets[]` to place packet buffers after the descriptor area inside each 8192-byte coherent page.

Primary functions are `xircom_probe()`, `xircom_remove()`, `xircom_open()`, `xircom_close()`, `xircom_start_xmit()`, `xircom_interrupt()`, `xircom_up()`, descriptor setup/removal helpers, Tx/Rx descriptor investigation helpers, link helpers, and transceiver initialization.

## Control Flow
Probe enables PCI, disables power management, requests regions, allocates netdev and two coherent 8192-byte pages, maps BAR0, initializes the card, reads the MAC address, sets up descriptors, registers the netdevice, performs transceiver setup, activates Tx/Rx, and triggers receive.

Open requests the shared IRQ, calls `xircom_up()`, marks the card open, and starts the queue. `xircom_up()` disables power management, sets up descriptors, enables link/Tx/Rx/common interrupts, enables promiscuous mode, drains any preexisting received packets, triggers Rx/Tx, and starts the queue.

Transmit scans for completed Tx descriptors, selects the current descriptor, copies skb data into the coherent Tx buffer, fills descriptor length and interrupt flags, stores the skb pointer, marks ownership with a memory barrier, triggers transmit, possibly stops the queue, and advances the descriptor index. Interrupt handling reads CSR5, ignores shared/hotplug invalid statuses, handles link changes through CSR12, clears interrupts, then scans all Tx and Rx descriptors.

Rx descriptor investigation allocates a fresh skb, copies packet data out of the coherent page, submits it with `netif_rx()`, updates stats, returns descriptor ownership to the card, and triggers receive.

## Dependencies
The file depends on Linux PCI, netdevice, etherdevice, DMA coherent allocation, skbuffs, interrupts, delays, bitops, and I/O accessors. It does not include `tulip.h`; it defines its own Tulip-like CSR constants.

## Integration Points
The local `net_device_ops` expose open/stop/transmit and optional poll-controller behavior. The PCI driver matches Xircom vendor device `0x0003` and is registered through `module_pci_driver(xircom_driver)`. Carrier state is updated from link interrupts, and stats are updated directly on the netdevice.

## Risks
Only four descriptors are available, so queue stop/wake behavior is important. Packets are copied into fixed 1536-byte buffers; the code comments note that transmit lengths should be multiples of four but do not enforce it. Interrupt clearing writes all bits and is marked FIXME. The driver enables promiscuous mode unconditionally in `xircom_up()`. Some transceiver setup is explicitly undocumented in comments. `deactivate_transmitter()` clears bit 1 rather than the transmit-enable bit used elsewhere, which is a suspicious hardware-control detail.

## Test/Build Signals
Build signals include the Xircom PCI ID table, `net_device_ops`, optional poll controller, and `module_pci_driver`. Runtime signals include probe revision/IRQ logs, link speed logs, receiver/transmitter activation failure errors, bogus packet length errors, and Tx/Rx stats. Validation should cover card insertion/removal, ifup/ifdown, link changes, four-descriptor saturation, Tx completion wakeups, Rx copy path, and shared IRQ handling.
