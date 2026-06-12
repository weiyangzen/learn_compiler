# Research: sources/linux/drivers/net/ethernet/marvell/sky2.h

## Purpose

`sky2.h` is the hardware contract for the Marvell Yukon-2 `sky2` Ethernet driver. It defines PCI configuration offsets, memory-mapped register addresses, bit fields, descriptor layouts, per-port/per-device state containers, and inline register access helpers used by the implementation file. It does not register a driver or implement packet flow by itself; its role is to make low-level Yukon-2 hardware programming readable and consistent.

## Important APIs/Data Structures

- `ETH_JUMBO_MTU` fixes the maximum jumbo MTU at 9000 bytes and also sizes the receive fragment array in `struct rx_ring_info`.
- Register enums cover PCI device registers, CSR registers, RAM interface, transmit arbiter, queue/BMU/prefetch units, RAM buffers, GMAC FIFO, WOL, PHY, GMAC, MIB counters, interrupt masks, descriptor opcodes, and status CSS bits.
- Chip identity enums identify Yukon-2 families and revisions, including XL, EC, EC Ultra, EX, FE, FE+, Supreme, Optima, Prime, and Optima 2.
- Descriptor structures `struct sky2_tx_le`, `struct sky2_rx_le`, and `struct sky2_status_le` define the packed little-endian hardware ring entries exchanged with the device.
- Software ring metadata lives in `struct tx_ring_info` and `struct rx_ring_info`, including SKB pointers, DMA addresses, DMA unmap metadata, and per-jumbo receive fragments.
- `enum flow_control` models negotiated flow-control modes as none, TX, RX, or both.
- `struct sky2_stats` wraps packet/byte counters with `u64_stats_sync`.
- `struct sky2_port` stores one netdev port's rings, producer/consumer indexes, PHY/link state, WOL, flags, flow control, stats, and optional debugfs node.
- `struct sky2_hw` stores the shared PCI device state: MMIO base, `pci_dev`, NAPI instance, up to two netdevs, chip identity, flags, status ring, timer/work items, MSI wait queue, and IRQ name storage.
- Inline helpers `sky2_read{8,16,32}`, `sky2_write{8,16,32}`, `gma_read{16,32,64}`, `gma_write16`, `gma_set_addr`, `get_stats{32,64}`, and `sky2_pci_read/write*` are the main local API exposed by the header.

## Control Flow

The header encodes the control flow expected by the C driver rather than executing it directly. Initialization code can read chip IDs and resource bits, reset hardware through `B0_CTST` and related controls, program PCI/clock/power state, bring queue/BMU/RAM units out of reset, configure GMAC and PHY registers, then post RX/TX/status descriptors. Runtime packet flow is represented by descriptor opcodes such as `OP_PACKET`, `OP_BUFFER`, `OP_LARGESEND`, RX status opcodes, and `OP_TXINDEXLE`. Interrupt handling is guided by masks such as `Y2_IS_BASE`, `Y2_IS_PORT_1`, `Y2_IS_PORT_2`, and hardware error masks. Statistics collection uses repeated GMAC reads through `get_stats32()` and `get_stats64()` to avoid torn multiword counter values.

## Dependencies

The file depends on Linux kernel networking, DMA, PCI, and MMIO conventions through types and macros used in declarations: `struct sk_buff`, `struct net_device`, `struct pci_dev`, `struct napi_struct`, `struct timer_list`, `struct work_struct`, `wait_queue_head_t`, `dma_addr_t`, `DEFINE_DMA_UNMAP_ADDR`, `DEFINE_DMA_UNMAP_LEN`, `u64_stats_sync`, little-endian integer types, and `readl/readw/readb/writel/writew/writeb`. It also depends on surrounding `sky2.c` code to supply allocation, interrupt handling, PHY access sequencing, and netdev operation implementations.

## Integration Points

- The implementation includes this header to map symbolic register names and bit masks to MMIO and PCI config space operations.
- `struct sky2_port` is the netdev-private per-port state that ties netdev lifecycle, rings, PHY state, and flow-control state to the shared `struct sky2_hw`.
- `struct sky2_hw` integrates with PCI probe/remove, NAPI, timers, restart work, and MSI setup.
- Descriptor layouts integrate directly with DMA ring allocation and device-owned/host-owned descriptor transitions.
- GMAC/PHY helper macros bridge logical port numbers to the two hardware MAC register windows.
- WOL and power-management bit definitions integrate with suspend/resume and wake configuration paths.

## Risks

- Register and bit definitions are hardware-sensitive; a wrong mask or offset can corrupt device state or hang DMA.
- Several enum values overlap intentionally for chip-specific meanings, so code must gate usage by chip ID/revision and capability flags.
- Descriptor structures are packed hardware ABI. Field order, size, and endian annotations must not drift.
- `get_stats32()` and `get_stats64()` spin until two consecutive reads match; broken or fast-changing hardware counters could extend this loop.
- `frag_addr[ETH_JUMBO_MTU >> PAGE_SHIFT ?: 1]` depends on compile-time arithmetic and the configured page size; receive cleanup must mirror allocation exactly.
- Accessor helpers use raw MMIO offsets and do not validate ranges, so callers must choose register spaces correctly.

## Test/Build Signals

- Build coverage comes from compiling the `sky2` driver that includes this header; type or macro drift should surface as compile errors in the Marvell Ethernet driver.
- Runtime smoke signals are successful PCI probe, correct chip/revision logging, netdev registration, link negotiation, RX/TX traffic, WOL behavior, and ethtool statistics.
- Hardware error paths can be observed through interrupts derived from `Y2_IS_ERROR` and `Y2_HWE_ALL_MASK`.
- Descriptor correctness is indirectly tested by stable traffic under checksum offload, VLAN offload, jumbo MTU, and large-send paths.
