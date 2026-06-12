# Research: sources/linux/drivers/net/wan/pci200syn.c

## Purpose
`pci200syn.c` is the Goramo PCI200SYN PCI synchronous serial driver. It configures a PLX PCI9052 bridge and HD64572 SCA-II controller, exposes two V.35/sync-serial HDLC ports, and handles line settings, DMA ring setup, interrupts, and device teardown.

## Important APIs/data structures
`plx9052` maps local PLX registers. `port_t` stores NAPI, netdevice, card pointer, TX lock, sync settings, ring indices, SCA register values, and channel number. `card_t` stores mapped RAM/SCA/PLX bases, ring layout, IRQ, and two ports. `new_memcpy_toio()` overrides `memcpy_toio` for chunked writes with readback flushing before including `hd64572.c`.

## Control flow
PCI probe enables the device, requests regions, allocates card and two HDLC devices, validates BAR sizes, maps PLX/SCA/RAM, resets PLX, detects RAM, computes per-port ring sizes, enables bridge interrupts, requests IRQ, initializes SCA, initializes each port, assigns `sca_attach`/`sca_xmit`, registers HDLC devices, and flushes SCA. Open calls `hdlc_open()`, `sca_open()`, interface setup, and SCA flush. Close closes SCA, flushes, and calls `hdlc_close()`. Ioctl supports `IF_GET_IFACE`, V.35/sync-serial settings, and protocol delegation through `hdlc_ioctl()`.

## Dependencies
The driver depends on PCI APIs, I/O memory mapping, PLX9052 register semantics, HD64572 helper code, generic HDLC, sync-serial ioctls, IRQ handling, and module parameter `pci_clock_freq`.

## Integration points
The PCI ID table matches PLX/Goramo PCI200SYN devices. Each hardware channel is an HDLC netdevice using generic protocol modules and SCA-II packet movement.

## Risks
The custom `memcpy_toio` override is included before shared helper code and changes write semantics for this driver only. Ring counts depend on detected RAM and the fixed dual-port assumption. Clock-frequency module parameter validation is necessary for baud generator calculations in shared code.

## Test/build signals
Signals include PCI probe success, RAM/ring count log, two registered HDLC channels, line ioctl acceptance/rejection, TX/RX through SCA queues, debug ring dump support, and clean resource release on remove.
