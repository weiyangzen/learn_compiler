# Research: sources/linux/drivers/net/ethernet/tehuti/tehuti.c

## Purpose

This file implements the legacy Tehuti Networks 10G PCI Ethernet driver. It owns PCI probe/remove, netdev registration, firmware loading, hardware reset/start/stop, interrupt and NAPI handling, Tx/Rx FIFO management, VLAN and multicast filtering, private register access ioctls, and ethtool support.

## Important APIs/Data Structures

- `bdx_pci_tbl` lists supported PCI device and subdevice IDs for Tehuti 10G adapters.
- `struct pci_nic` groups board-level MMIO mapping, interrupt type, port count, and per-port `struct bdx_priv` pointers.
- `struct bdx_priv` is the per-netdev runtime state defined in `tehuti.h`; this file fills its FIFO, NAPI, stats, PCI, and interrupt-coalescing fields.
- `bdx_netdev_ops` exposes `.ndo_open`, `.ndo_stop`, `.ndo_start_xmit`, `.ndo_siocdevprivate`, multicast mode programming, MTU changes, MAC address updates, and VLAN filter updates.
- The ethtool implementation provides driver info, link settings, link state, interrupt coalescing, ring sizing, strings, statistics count, and hardware L2 statistics.
- FIFO helpers such as `bdx_fifo_alloc()`, `bdx_rx_init()`, `bdx_tx_init()`, `bdx_rx_alloc_skbs()`, `bdx_rx_receive()`, and `bdx_tx_cleanup()` operate on the register/FIFO layout declared in `tehuti.h`.

## Control Flow

- Module load runs `bdx_module_init()`, initializes Tx descriptor-size tables with `init_txd_sizes()`, prints driver identity, and registers `bdx_pci_driver`.
- PCI probe enables the device, sets a 64-bit coherent DMA mask, requests BAR regions, maps MMIO, resets hardware, selects port count, optionally enables MSI if compiled, allocates one netdev per port, initializes `bdx_priv`, installs NAPI and ethtool/netdev ops, reads the MAC address, and registers each netdev.
- `bdx_open()` resets/start hardware, initializes Tx/Rx rings, requests the interrupt, enables NAPI and interrupts, starts the queue, and turns carrier state according to link.
- Interrupt handling enters `bdx_isr_napi()`, masks interrupts, accounts extra interrupt causes through `bdx_isr_extra()`, schedules NAPI, and lets `bdx_poll()` receive packets, clean Tx completions, and re-enable interrupts after the budget is satisfied.
- Tx starts in `bdx_tx_transmit()`, maps SKB fragments into physical buffer-list descriptors, pushes descriptors to the Tx FIFO, optionally delays write-pointer updates, and stops the queue when space is low. `bdx_tx_cleanup()` consumes Tx-free completions and releases DMA mappings/SKBs.
- Rx initialization allocates an RX descriptor database and RX free/data FIFOs. `bdx_rx_alloc_skbs()` posts buffers, `bdx_rx_receive()` consumes done descriptors, validates error bits and VLAN tags, builds SKBs, updates stats, and recycles or frees buffers.
- Close/remove paths stop queues and NAPI, disable interrupts, free IRQs, stop hardware, release Tx/Rx resources, unregister netdevs, unmap MMIO, release PCI regions, and disable the device.

## Dependencies

- Kernel PCI, DMA, firmware, netdevice, NAPI, VLAN, ethtool, MII, SKB, interrupt, and user-copy APIs.
- Register offsets, descriptors, FIFO structures, bitfield macros, and driver constants from `tehuti.h`.
- Firmware file `tehuti/bdx.bin`, loaded by `bdx_fw_load()` and declared through `MODULE_FIRMWARE()`.
- Hardware statistics are read from L2 statistic registers and copied into `struct bdx_stats`.

## Integration Points

- PCI subsystem integration is through `struct pci_driver bdx_pci_driver`.
- Network stack integration is through `register_netdev()`, `bdx_netdev_ops`, NAPI, VLAN offload features, checksum/TSO feature flags, and carrier/queue control.
- Ethtool integration exposes ring size, interrupt coalescing, fixed 10G full-duplex link settings, and optional hardware counters.
- Private ioctl integration uses `.ndo_siocdevprivate` to read and write checked device register offsets for diagnostic access.
- Firmware integration uses Tx descriptors before normal operation to load device firmware.

## Risks

- Error unwinding in `bdx_probe()` allocates multiple netdevs under one board object; partial multi-port failure must avoid leaking already allocated ports.
- The driver uses private locking in LLTX mode. Tx path, Tx cleanup, and multicast programming depend on correct `priv->tx_lock` coverage.
- The private register ioctl can touch device state if range checking or operation validation is weakened.
- DMA lifetime is spread across SKB maps, FIFO descriptors, and Tx/Rx databases; missing cleanup can leak mappings or free buffers still visible to hardware.
- Firmware loading through Tx descriptors couples early initialization to descriptor sizing and reset ordering.
- The driver has many legacy-style compile-time switches (`BDX_TSO`, `BDX_LLTX`, `BDX_DELAY_WPTR`, optional `BDX_MSI`) that alter synchronization and interrupt behavior.

## Test/Build Signals

- Build signal: `CONFIG_TEHUTI` should compile this file into `tehuti.o` and link all functions declared in `tehuti.h`.
- Probe signal: logs from `print_driver_id()`, `print_hw_id()`, `print_fw_id()`, and `print_eth_id()` confirm module, PCI, firmware, and netdev initialization.
- Runtime signal: `ip link set <dev> up` should exercise reset, firmware load, ring allocation, IRQ request, NAPI enablement, and link change handling.
- Ethtool signal: `ethtool -c`, `ethtool -g`, `ethtool -S`, and link settings should reflect coalescing, FIFO sizing, optional stats, and fixed 10G full-duplex capability.
- Failure signal: allocation failures, firmware load errors, invalid private ioctl ranges, and RX descriptor error bits are explicitly surfaced through errors or stats.
