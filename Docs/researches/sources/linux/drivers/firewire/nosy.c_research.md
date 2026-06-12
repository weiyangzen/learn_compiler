# Research: sources/linux/drivers/firewire/nosy.c

## Purpose
This file implements the `nosy` snoop-mode driver for TI PCILynx IEEE 1394 PCI controllers. Unlike the normal OHCI host-controller path, it configures PCILynx hardware to passively capture FireWire traffic and exposes captured packets through a misc character device for userspace tracing.

## Important APIs/Data Structures
`struct pcilynx` owns the PCI device, MMIO registers, receive PCL descriptors, coherent receive buffer, misc device, client list, card-list linkage, and kref. `struct pcl` models the 128-byte PCILynx packet control list descriptor. `struct client` represents one open file with a tcode filter and `struct packet_buffer`. `struct packet_buffer` is a circular byte buffer containing variable-length `struct packet` records plus counters, an atomic occupied size, and a wait queue. The file operations are `nosy_open`, `nosy_release`, `nosy_read`, `nosy_poll`, and `nosy_ioctl`.

## Control Flow
`add_card()` probes supported TI PCILynx PCI devices, enables PCI bus mastering, maps registers, allocates coherent receive descriptors and a 16 KiB receive buffer, builds a receive PCL chain, resets and configures the chipset, enables snoop mode, starts DMA channel 0, requests a shared IRQ, registers the `nosy` misc device, and links the card globally. Userspace opens the misc device through `nosy_open()`, which finds the matching `pcilynx`, allocates a client, and initializes a 128 KiB packet buffer. `NOSY_IOC_START` adds the client to the interrupt fanout list, `NOSY_IOC_STOP` removes it, `NOSY_IOC_FILTER` sets a tcode bitmask, and `NOSY_IOC_GET_STATS` returns packet/loss counters.

Interrupt flow starts in `irq_handler()`, which rejects non-owned or ejected-card interrupts, clears link status and PCI status in the documented order, reports bus resets to all active clients, and on DMA0 halt calls `packet_irq_handler()`. Packet handling stamps the receive buffer with a microsecond timestamp, derives a tcode mask or PHY-packet mask, copies matching records into each active client's circular buffer, wakes readers, and restarts the receive PCL. Removal deregisters the misc device, disables interrupts, wakes readers, frees coherent buffers, unmaps registers, disables the PCI device, and drops the card reference.

## Dependencies
The file depends on Linux PCI, miscdevice, file operations, user copy, wait queues, poll, DMA coherent allocation, krefs, locks, timekeeping, and PCILynx register/PCL constants from `nosy.h`. The user ABI comes from `nosy-user.h`.

## Integration Points
The driver is registered with `module_pci_driver()` against TI vendor/device ID `0x8000`. Userspace integrates through `/dev/nosy` and the ioctl/read ABI in `nosy-user.h`. The hardware integration is entirely PCILynx-specific and independent of `fw_card`, `ohci.c`, and the normal FireWire core transaction paths.

## Risks
The packet buffer is a lockless circular structure protected indirectly by the client-list spinlock during interrupt writes and by atomic size updates during reads; record wrap handling must remain consistent to avoid corrupting captures. If userspace provides a read buffer smaller than the next packet, `packet_buffer_get()` returns 0 without consuming it, which can surprise simple readers. `packet_buffer_put()` drops records when full and only increments a loss counter. Hot unplug is signaled through list removal and waitups, so open clients must tolerate `-ENODEV` or hangup. The driver is specialized for old PCILynx hardware and uses chipset-specific reset and snoop mode sequencing.

## Test/Build Signals
Build signals include successful compilation with PCI, miscdevice, DMA mapping, and the PCILynx constants. Runtime signals include device creation for supported TI PCILynx cards, `NOSY_IOC_START` enabling capture, `poll()` waking on packets or hangup, increasing packet/loss stats under traffic, bus-reset timestamp records, and clean removal with blocked readers awakened.
