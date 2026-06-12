# Research: sources/linux/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe.h

## Purpose
`pch_gbe.h` is the shared hardware and driver contract for the PCH Gigabit Ethernet implementation. It defines register layout, bit masks, descriptor formats, ring state, adapter state, statistics, and cross-file function prototypes.

## Important APIs/Data Structures
`struct pch_gbe_regs` maps the MAC register block used by `ioread32` and `iowrite32`. `struct pch_gbe_mac_info`, `struct pch_gbe_phy_info`, and `struct pch_gbe_hw` hold MAC/PHY configuration and the register pointer. TX and RX descriptors are `struct pch_gbe_tx_desc` and `struct pch_gbe_rx_desc`; software bookkeeping uses `struct pch_gbe_buffer`, `struct pch_gbe_tx_ring`, and `struct pch_gbe_rx_ring`.

The high-level private state is `struct pch_gbe_adapter`, which contains locks, IRQ state, `net_device`, `pci_dev`, NAPI, hardware state, stats, reset work, MII info, watchdog timer, WOL state, rings, RX buffer sizing, hardware timestamp flags, PTP PCI device, and platform private data. The header also defines exported internal prototypes for up/down/reset, ring setup/free, stats update, option validation, ethtool registration, flow control, and MIIM access.

## Control Flow
The header does not execute code directly, but its structures drive the runtime flow. Probe fills `pch_gbe_adapter` and `pch_gbe_hw`; open allocates rings described here; TX and RX paths consume descriptor and buffer definitions; ethtool reads stats and registers using the same structures; PHY code uses `pch_gbe_hw` and MIIM access.

## Dependencies
The definitions rely on Linux netdev, PCI, MII, NAPI, timers, workqueues, DMA address types, spinlocks, PTP-related state, and memory-mapped register access patterns. It also includes constants from Ethernet and kernel networking headers through its includers.

## Integration Points
Every PCH GbE source file in this directory includes this header. It is the integration boundary between `pch_gbe_main.c`, `pch_gbe_ethtool.c`, `pch_gbe_param.c`, and `pch_gbe_phy.c`. The `pch_gbe_hw_to_adapter` macro lets lower-level hardware helpers recover the owning adapter.

## Risks
The MMIO register structure must match hardware layout exactly; field changes can corrupt device programming. Descriptor status bit definitions drive DMA ownership, so semantic mistakes can leak buffers or stall rings. The header exposes many cross-file fields, making it easy for changes in one source file to silently affect another. Some comments and prototypes refer to older split names such as `pch_gbe_mac.c`, while the actual functions live in the current file set.

## Test/Build Signals
Build signals are compile success across all four PCH GbE implementation files and absence of unresolved symbols from the prototypes. Runtime validation should focus on register programming, descriptor ownership transitions, stats layout used by ethtool, MTU-dependent buffer sizing, WOL state, and PTP timestamp fields.
