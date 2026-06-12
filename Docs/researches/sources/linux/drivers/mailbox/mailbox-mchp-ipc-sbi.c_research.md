# Research: sources/linux/drivers/mailbox/mailbox-mchp-ipc-sbi.c

## Purpose
This driver exposes Microchip inter-processor communication through vendor SBI calls as a Linux mailbox controller. It supports the MIV IHC hardware type and maps SBI-managed channels to mailbox channels.

## Important APIs/Data Structures
- `struct mchp_ipc_sbi_mbox` stores the device, channel array, per-cluster IRQ config, probe buffer, controller, and hardware type.
- `struct mchp_ipc_sbi_chan` is the per-channel private data from `linux/mailbox/mchp-ipc.h`; this file fills IDs, channel buffers, physical addresses, and max message size.
- SBI payload structs include `mchp_ipc_mbox_info`, `mchp_ipc_init`, `mchp_ipc_status`, and `mchp_ipc_sbi_msg`.
- `mchp_ipc_ops` implements startup, send, and shutdown.
- SBI function IDs include probe, channel init, send, receive, and status.

## Control Flow
Probe first checks the Microchip vendor SBI extension, allocates a probe buffer, calls SBI probe to discover hardware type and channel count, allocates channels and per-channel private data, requests per-online-CPU aggregate IRQs named by hart ID, and registers the mailbox controller. Startup allocates TX/RX SBI command buffers, calls SBI channel init to discover maximum message size, then allocates TX/RX payload buffers. Send copies client data into the TX payload buffer, builds an SBI send descriptor containing the physical address and size, and invokes the channel send SBI call. The aggregate ISR identifies the hart/cluster for the interrupt, calls SBI status, iterates status bits, receives data for message-present bits and calls `mbox_chan_received_data()`, or calls receive for clear/ack bits and reports `mbox_chan_txdone()`. Shutdown frees per-channel buffers.

## Dependencies
The driver depends on RISC-V SBI support, Microchip vendor ID definitions, CPU-to-hart mapping, online CPU iteration, platform named IRQs, mailbox controller APIs, DMA/physical address visibility via `__pa()`, and public Microchip IPC mailbox message types.

## Integration Points
Device tree compatible is `microchip,sbi-ipc`. Mailbox clients select channels by one mailbox cell, the channel ID. Client messages use `struct mchp_ipc_msg`, with payload buffer and size. The controller advertises `txdone_irq = true`.

## Risks
The driver uses `kmalloc()` buffers and `__pa()` rather than DMA mapping APIs; this relies on SBI/hardware expectations about physical accessibility. Aggregate status channel ID calculation is nontrivial and tied to cluster/channel topology. Missing per-hart IRQs fail probe. Buffer allocation happens at channel startup, so send before successful startup would dereference uninitialized per-channel buffers.

## Test/Build Signals
Build should validate RISC-V SBI symbols and the public `mchp-ipc` channel/message structures. Runtime tests should cover absent SBI extension, probe information parsing, named hart IRQ discovery, channel init max-size handling, send/receive SBI errors, txdone status bits, invalid channel OF translation, and shutdown buffer freeing.
