# Research: sources/linux/drivers/net/ethernet/amd/pcnet32.c

## Purpose
`pcnet32.c` is a complete Ethernet netdev driver for AMD PCnet32/PCnetPCI-family controllers, including PCI and optional VLB probing. It manages 32-bit descriptor rings, DMA-mapped packet buffers, NAPI receive/transmit completion, MII/media handling, ethtool diagnostics, multicast filtering, suspend/resume, and module parameters.

## Important APIs/Data Structures
The main private state is `struct pcnet32_private`, containing the initialization block, RX/TX rings, DMA addresses, skb arrays, access-method table, spinlock, ring indices, NAPI state, MII state, watchdog timer, PHY mask, chip version, and module-option-derived media flags. Hardware layout structures are `struct pcnet32_init_block`, `struct pcnet32_rx_head`, and `struct pcnet32_tx_head`. Register access is abstracted by `struct pcnet32_access`, with 16-bit WIO and 32-bit DWIO implementations.

Kernel-facing APIs are `pcnet32_probe_pci()`, `pcnet32_remove_one()`, `pcnet32_open()`, `pcnet32_close()`, `pcnet32_start_xmit()`, `pcnet32_interrupt()`, `pcnet32_poll()`, `pcnet32_ioctl()`, ethtool ops, PM suspend/resume callbacks, and module init/exit. The driver registers `pcnet32_netdev_ops`, `pcnet32_ethtool_ops`, and a `pci_driver`.

## Control Flow
Module init initializes the debug mask, registers the PCI driver, optionally probes VLB I/O addresses, and succeeds if PCI registration or at least one card is found. PCI probe enables the device, sets bus mastering and a 32-bit DMA mask, requests the I/O region, then calls `pcnet32_probe1()`. The shared probe path detects WIO/DWIO access, reads chip version, configures chip-family features, allocates a net_device, reads the MAC from CSRs/PROM, allocates coherent init/ring memory, scans MII PHYs, initializes netdev/NAPI/ethtool state, registers the netdev, and enables LED writes.

Open requests the IRQ, resets the chip, switches to 32-bit mode, applies media and duplex settings, configures MII or legacy port behavior, loads multicast state, initializes RX/TX rings, enables NAPI, writes init-block addresses to CSRs, starts initialization, starts the queue, checks media, starts the watchdog on newer chips, and enables normal interrupts. Transmit maps the skb for DMA, fills the next TX descriptor, sets ownership last, advances the producer, kicks transmit poll, and stops the queue if the next descriptor is occupied.

Interrupt handling acknowledges CSR0 events, updates error counters, masks interrupts through CSR3, and schedules NAPI. NAPI drains RX descriptors with `pcnet32_rx()`, handles TX completions with `pcnet32_tx()`, restarts after FIFO errors if needed, unmasks interrupts when the budget is not exhausted, and completes polling. Close stops timer, queue, and NAPI, stops the chip, switches back to 16-bit mode for warm reboot compatibility, frees IRQ, and purges RX/TX buffers.

## Dependencies
The file depends on Linux PCI, netdevice, NAPI, ethtool, MII, DMA mapping, timers, spinlocks, CRC32 multicast hashing, and I/O port APIs. It uses PCI IDs for AMD and a Trident-vendor IBM variant. It also uses architecture DMA/IRQ headers because it supports legacy non-PCI probing.

## Integration Points
The driver integrates with the network stack through `register_netdev()`, `netif_receive_skb()`, `netif_start_queue()`, NAPI, ethtool, generic MII ioctls, PM callbacks, and PCI driver registration. Ettool provides link settings, ring resizing, register dump, offline loopback test, LED blink, and message level controls. The module parameters configure debug level, interrupt work budget, RX copy threshold, transmit start point, VLB probing, initial media options, full duplex, and HomePNA mode.

## Risks
Ring ownership ordering is critical; the driver uses barriers before handing descriptors to hardware. Ring resizing during runtime stops the netdev/NAPI and restarts the chip, so locking and error rollback matter. The shared probe path assumes `pdev` for coherent allocations even though VLB probing passes `NULL`, which is a compatibility-sensitive area in this source. MII multi-PHY handling isolates and switches PHYs manually. Timeout and FIFO recovery purge TX packets rather than replaying them. Legacy I/O probing and 16-bit mode restoration are hardware-specific and easy to regress.

## Test/Build Signals
Build signals include successful compilation of PCI, MII, ethtool, NAPI, and PM paths. Runtime signals include PCI probe logs with chip version and MAC, successful `ip link set up`, TX/RX packet counters, NAPI interrupt moderation without stuck interrupts, ethtool link/ring/register operations, offline loopback test, watchdog link-change logs, suspend/resume reopen behavior, and clean remove/module unload. VLB behavior is gated by the `pcnet32vlb` parameter.
