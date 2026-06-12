# Research: sources/linux/drivers/net/ethernet/fealnx.c

## Purpose
This file implements the Myson/Fealnx MTD-8xx PCI Ethernet driver. It handles PCI probe/remove, netdev operations, descriptor-ring setup, bit-banged MDIO, PHY/link monitoring timers, interrupt-driven RX/TX processing, multicast filtering, ethtool support, and recovery from TX/RX stalls.

## Important APIs/Data Structures
- `struct fealnx_desc` is the RX/TX DMA descriptor with hardware status/control/buffer/next fields plus software next-descriptor and skb pointers.
- `struct netdev_private` stores rings, DMA addresses, locks, timers, saved reset state, link/PHY mode, MII info, PCI device, MMIO base, and queue counters.
- `netdev_ops` registers open, stop, xmit, stats, multicast, MII ioctl, TX timeout, and MAC address helpers.
- `netdev_ethtool_ops` provides driver info, MII link settings, nway reset, link, and debug message level support.
- `fealnx_pci_tbl` binds PCI IDs `1516:0800`, `1516:0803`, and `1516:0891`.

## Control Flow
`fealnx_init_one()` enables the PCI device, requests regions, maps the selected BAR, allocates netdev state and coherent RX/TX rings, reads the MAC address from registers, resets the chip, discovers MII or built-in PHYs, applies module media options, then registers the netdev. Open resets the chip, requests a shared IRQ, writes the MAC address, initializes rings, programs ring base registers and bus/control masks, derives current link mode, starts the queue, enables interrupts, and starts link/reset timers. TX fills the current descriptor, maps the skb data, marks it owned by hardware, advances queue state, and polls TX. The shared interrupt handler masks interrupts, acknowledges ISR bits, services RX, TX completion, counter overflow, underflow, buffer-unavailable recovery, and schedules a reset timer if work exceeds `max_interrupt_work`. RX loops descriptors, handles errors or oversized/multi-descriptor frames, optionally copies tiny frames, hands packets to `netif_rx()`, then refills descriptors. Close stops queues and chip engines, deletes timers, frees IRQ, unmaps queued skbs, and leaves coherent rings for remove.

## Dependencies
The driver depends on PCI, netdevice, ethtool, MII helpers, DMA mapping, timers, CRC32 multicast hashing, I/O accessors, and architecture I/O details. It conditionally uses I/O BAR 0 on non-Alpha systems and memory BAR 1 otherwise.

## Integration Points
PCI core calls probe/remove through `module_pci_driver()`. The network stack uses `netdev_ops`, ethtool uses MII-backed operations, and users can tune module parameters such as `debug`, `rx_copybreak`, `multicast_filter_limit`, `options`, and `full_duplex`. PHY access is implemented through the local bit-banged MDIO routines backing `mii_if_info`.

## Risks
- The code is old-style interrupt driven and lacks NAPI, so heavy RX loads can spend too long in IRQ context and trigger reset handling.
- TX maps only linear skb data in the compiled `one_buffer` path and does not check DMA mapping errors.
- `two_buffer` code is disabled and contains an apparent stale `ep->pci_dev` reference.
- Ring sizes are very small (`TX_RING_SIZE` 6, `RX_RING_SIZE` 12), increasing pressure under bursty traffic.
- Hardware/PHY mode logic has many vendor-specific branches and magic constants, making regressions likely without real hardware.

## Test/Build Signals
Build signals include clean PCI module compilation and no references from disabled branches. Runtime signals include successful PCI registration, MAC/IRQ probe log, detected PHY messages, working ethtool MII operations, link timer updates, absence of "Too much work at interrupt" warnings, and stable RX/TX counters under traffic.
