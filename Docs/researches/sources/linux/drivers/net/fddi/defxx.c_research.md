# Research: sources/linux/drivers/net/fddi/defxx.c

## Purpose

`defxx.c` is the Linux network driver for DEC PDQ-based FDDI controllers across three buses: TURBOchannel DEFTA, EISA DEFEA, and PCI DEFPA. It registers bus drivers, allocates an `alloc_fddidev()` network device, maps or reserves adapter resources, initializes PDQ DMA command/descriptor state, and exposes normal netdevice operations for opening, closing, transmitting, receiving, multicast filtering, MAC override, and statistics collection.

The file contains both the OS-facing network device glue and the low-level PDQ port-interface code. It is therefore the integration point between Linux networking, bus enumeration, DMA memory, interrupt handling, and the hardware command protocol defined in `defxx.h`.

## Important APIs and Data Structures

- Netdevice operations are collected in `dfx_netdev_ops`: `dfx_open`, `dfx_close`, `dfx_xmt_queue_pkt`, `dfx_ctl_get_stats`, `dfx_ctl_set_multicast_list`, and `dfx_ctl_set_mac_address`.
- Bus registration uses `struct pci_driver dfx_pci_driver`, `struct eisa_driver dfx_eisa_driver`, and `struct tc_driver dfx_tc_driver`, all funneled into `dfx_register()` and `dfx_unregister()`.
- The private device state is `DFX_board_t` from `defxx.h`. `defxx.c` relies on its DMA pointers, producer register shadows, CAM tables, filter state, link flag, receive buffer table, transmit descriptor table, spinlock, bus device pointer, and statistics counters.
- PDQ DMA state is built around `PI_DESCR_BLOCK`, `PI_CONSUMER_BLOCK`, `PI_DMA_CMD_REQ`, `PI_DMA_CMD_RSP`, `PI_TYPE_1_PROD_REG`, and `PI_TYPE_2_PROD_REG`.
- Low-level register helpers `dfx_port_write_long()` and `dfx_port_read_long()` switch between MMIO and port I/O through `bp->mmio`, using `writel`/`readl` with barriers for MMIO and `outl`/`inl` for port space.
- Command helpers include `dfx_hw_port_ctrl_req()` for PDQ port control commands and `dfx_hw_dma_cmd_req()` for firmware DMA commands posted through command request and response rings.

## Control Flow

Module initialization calls `dfx_init()`, which registers PCI, EISA, and TC drivers in order and unwinds prior registrations on error. Each bus probe reaches `dfx_register()`, which allocates the FDDI netdevice, enables PCI if needed, selects MMIO with fallback to port I/O, reserves resources, maps MMIO if used, sets netdevice operations, and calls `dfx_driver_init()`. Driver initialization performs bus-specific setup, validates default configuration, resets the PDQ to DMA-unavailable, reads the factory MAC address, allocates one coherent DMA block, and carves it into descriptor, command request, command response, receive, and consumer areas.

Opening the interface requests a shared IRQ, restores the factory MAC, clears local CAM tables and filter flags, initializes the spinlock, sets a reset type, and calls `dfx_adap_init()`. Adapter initialization disables PDQ interrupts, resets the adapter, clears interrupt/register shadows, programs burst size, consumer block and descriptor block addresses, sends character and SNMP configuration commands, updates CAM and filters, initializes receive descriptors, issues the START command, and reenables default interrupts.

Interrupt flow starts in `dfx_interrupt()`. PCI and EISA paths first verify that this device raised the interrupt and temporarily mask bus-side interrupts; TC checks PDQ pending bits directly. All paths enter `dfx_int_common()` under `bp->lock`. Common handling completes transmitted packets through `dfx_xmt_done()`, processes receive frames through `dfx_rcv_queue_process()`, writes the combined Type 2 producer register, and processes Type 0 events when pending. Type 0 events handle serious errors, transmit flush requests, link state changes, and halted-state recovery with adapter reinitialization.

Transmit flow in `dfx_xmt_queue_pkt()` stops the net queue, validates FDDI LLC length, checks link availability, prepends the three-byte packet request header, maps the skb for DMA, fills one transmit descriptor, updates the driver transmit descriptor table, advances the producer index, writes the Type 2 producer register, and wakes the queue. Completion unmaps DMA and consumes skb references in `dfx_xmt_done()`. Close and error paths use `dfx_xmt_flush()` to free outstanding transmit skb references.

Receive flow initializes a fixed pattern of receive descriptors in `dfx_rcv_init()`. With dynamic buffers enabled, each descriptor points to an aligned skb DMA buffer. `dfx_rcv_queue_process()` compares the driver completion index with the adapter consumer index, reads the FMC descriptor from DMA data, accounts for CRC/frame/length errors, either copies small packets or swaps in a new skb for larger packets, calls `fddi_type_trans()`, submits frames with `netif_rx()`, updates counters, and advances completion and producer indices. `dfx_rcv_flush()` unmaps and frees dynamically allocated receive skb objects.

## Dependencies

- Linux kernel networking APIs: `alloc_fddidev`, `register_netdev`, `unregister_netdev`, `netif_start_queue`, `netif_stop_queue`, `netif_wake_queue`, `netif_rx`, `fddi_type_trans`, multicast list iteration, and FDDI statistics types.
- Linux DMA API: `dma_alloc_coherent`, `dma_free_coherent`, `dma_map_single`, `dma_unmap_single`, `dma_sync_single_for_cpu`, and `dma_mapping_error`.
- Bus frameworks: PCI, EISA, and TURBOchannel registration, device ID tables, resource reservation, and IRQ metadata.
- MMIO and port I/O primitives: `ioremap`, `iounmap`, `request_mem_region`, `request_region`, `readl`, `writel`, `inb`, `outb`, `inl`, and `outl`.
- Hardware ABI constants and structures from `defxx.h`.

## Integration Points

- The main source-facing integration is with `defxx.h`, which supplies all PDQ, PFI, ESIC, descriptor, command, and private-board definitions.
- Kernel build integration is via the FDDI driver Makefile and Kconfig entries outside this work item; inside this file, module metadata and `module_init`/`module_exit` provide load and unload entry points.
- Runtime integration with Linux networking happens entirely through `dfx_netdev_ops` and the FDDI helpers supplied by `<linux/fddidevice.h>`.
- Bus integration is factored so all bus-specific probe callbacks call `dfx_register()`, and all remove callbacks call `dfx_unregister()`. The bus-specific differences remain in resource discovery, interrupt checks/masking, and ESIC/PFI setup.

## Risks

- The driver assumes 32-bit physical addresses in descriptor fields, even though it has DMA API conversion history. Any platform or DMA mask mismatch can corrupt descriptors.
- Command operations poll with long busy waits and return timeout codes. Recovery code often disables interrupts after reset failure, which can leave the interface inert until close/remove.
- `dfx_xmt_queue_pkt()` maps DMA before checking descriptor availability. On the busy return path after the descriptor ring is found full, the code pulls the PRH and returns `NETDEV_TX_BUSY` without an obvious DMA unmap at that point.
- Receive processing uses hardware-provided descriptors embedded in DMA buffers and depends on exact padding and alignment offsets. An offset or endian regression would affect every received frame.
- Interrupt and transmit paths rely on `bp->lock` and explicit bus interrupt masking. Reentrancy assumptions are documented in comments and are important because producer/consumer indices are shared with IRQ code.
- CAM capacity is fixed at 62 usable entries. Excess multicast addresses force group-promiscuous mode, which can substantially increase receive traffic.

## Test and Build Signals

- Build coverage should compile this driver under combinations of `CONFIG_PCI`, `CONFIG_EISA`, `CONFIG_TC`, and `CONFIG_HAS_IOPORT`, because several declarations and code paths are configuration-dependent.
- A useful compile signal is that `defxx.c` can include `defxx.h` and instantiate all bus driver objects without missing symbols for disabled bus types.
- Runtime signals include successful probe logs showing DEFTA/DEFEA/DEFPA model, MMIO or I/O address, IRQ, and hardware address; successful `register_netdev`; clean open and close; and absence of timeout messages from `dfx_hw_dma_uninit()`, `dfx_hw_dma_cmd_req()`, and `dfx_hw_port_ctrl_req()`.
- Functional signals include link-available state changes, successful transmit completion accounting, receive packet accounting, multicast filter/CAM updates, and valid FDDI statistics returned from `dfx_ctl_get_stats()`.
