# Research: sources/linux/drivers/net/ethernet/marvell/skge.h

## Purpose

`skge.h` is the hardware contract header for the Marvell Yukon/SysKonnect `skge` Ethernet driver family. It does not implement packet I/O itself; instead, it names PCI configuration registers, MMIO control/status registers, descriptor layouts, queue/RAM-buffer offsets, PHY register bits, MAC register bits, Wake-on-LAN controls, and compact accessor helpers used by the companion driver implementation.

The file covers both older Genesis/XMAC-style hardware and Yukon/GMAC-style hardware. That dual coverage explains the large number of register groups: common CSR blocks, interrupt moderation, BMU queues, RAM buffers, MAC FIFOs, PHY definitions for Broadcom/Marvell devices, XMAC registers, GMAC registers, MIB counters, and WOL pattern controls all live in one include file.

## Important APIs and Data Structures

The primary data structures are the descriptor and driver-state shapes consumed by the C driver:

- `struct skge_rx_desc` and `struct skge_tx_desc` define the DMA descriptor formats exchanged with hardware. Both include descriptor control, next-descriptor offset, DMA low/high address words, and status/control fields; RX additionally carries timestamp and two checksum fields, while TX carries checksum offset/write/start fields.
- `struct skge_element` is the software wrapper around a descriptor. It links ring elements, points at the descriptor, stores the associated `struct sk_buff`, and carries DMA unmap metadata via `DEFINE_DMA_UNMAP_ADDR` and `DEFINE_DMA_UNMAP_LEN`.
- `struct skge_ring` tracks a ring with `to_clean`, `to_use`, `start`, and `count`, giving the implementation separate producer/consumer cursors.
- `struct skge_hw` is the per-adapter object: MMIO base, PCI device, hardware lock, interrupt mask, up to two `net_device` pointers, chip/PHY identity, RAM sizing, PHY address/lock/tasklet, and a flexible IRQ-name tail.
- `struct skge_port` is the per-netdev object: hardware back-pointer, NAPI object, port index, message mask, TX/RX rings, receive buffer sizing, link timer, flow-control state, WOL/autoneg/speed/duplex/advertising state, coherent ring memory, and optional debugfs entry.

Important helper APIs are the inline MMIO accessors:

- `skge_read8/16/32()` and `skge_write8/16/32()` wrap `readb/readw/readl` and `writeb/writew/writel` against `hw->regs + reg`.
- `SK_REG(port, reg)` maps per-port register offsets into the shared register space.
- `SK_XMAC_REG(port, reg)` plus `xm_read16/32()`, `xm_write16/32()`, `xm_outhash()`, and `xm_outaddr()` access the XMAC register model.
- `SK_GMAC_REG(port, reg)` plus `gma_read16/32()`, `gma_write16()`, and `gma_set_addr()` access the GMAC register model.
- `Q_ADDR(reg, offs)`, `RB_ADDR(offs, queue)`, `WOL_REGS(port, x)`, and `WOL_PATT_RAM_BASE(port)` encode common address calculations for queues, RAM buffers, and Wake-on-LAN blocks.

The many enums are also API surface. Key groups include `enum csr_regs`, interrupt bits such as `IS_*`, descriptor control bits such as `BMU_*`/`CSR_*`, queue constants `Q_R1`, `Q_XA1`, `Q_R2`, `Q_XA2`, PHY register/bit definitions, GMAC status/control definitions, receive-frame status bits (`GMR_FS_*`), XMAC mode/status bits, and WOL control bits.

## Control Flow

As a header, `skge.h` has no runtime control flow beyond inline register access. The intended flow is declarative:

1. Driver code identifies chip/PHY properties using PCI, CSR, and PHY constants from this header.
2. It initializes global device blocks through `B0_*`, `B2_*`, `B3_*`, interrupt, timer, and RAM-interface registers.
3. It configures per-port queues using `Q_ADDR()` and `RB_ADDR()` along with BMU/RAM-buffer control bits.
4. It builds RX/TX rings using `struct skge_rx_desc`, `struct skge_tx_desc`, `struct skge_element`, and `struct skge_ring`.
5. It programs either XMAC or GMAC registers using the corresponding helper functions.
6. It reads interrupt, frame-status, MAC-statistic, and PHY-state bits to drive packet completion, link state, and error handling.

The inline helpers impose important ordering expectations on callers: they only perform raw MMIO loads/stores. Any required locking, DMA barriers, descriptor ownership transitions, reset sequencing, or posted-write flushes must be supplied by the `.c` implementation.

## Dependencies

The header directly includes `<linux/interrupt.h>` and uses kernel networking and PCI types that are expected to be visible from driver translation units:

- Linux kernel integer aliases such as `u8`, `u16`, and `u32`.
- `struct pci_dev`, `struct net_device`, `struct napi_struct`, `struct timer_list`, `struct tasklet_struct`, `struct dentry`, and `struct sk_buff`.
- MMIO primitives `readb/readw/readl` and `writeb/writew/writel`.
- DMA unmap metadata macros `DEFINE_DMA_UNMAP_ADDR` and `DEFINE_DMA_UNMAP_LEN`.
- Ethernet autonegotiation and speed/duplex constants are stored in `struct skge_port` fields but defined by broader networking headers included by users of this header.

The register definitions encode hardware dependencies on Marvell Yukon/Genesis, SysKonnect-branded PCI IDs, Broadcom PHYs, Marvell PHYs, XMAC II, GMAC, and integrated RAM-buffer/BMU blocks.

## Integration Points

The most important integration point is the companion `skge` driver implementation, which includes this header to gain:

- Register addresses for PCI BAR MMIO operations.
- Bit masks for reset, interrupt, BMU, RAM-buffer, MAC FIFO, PHY, WOL, and statistics paths.
- Descriptor structures for coherent DMA ring allocation.
- Per-adapter and per-port private structures for netdev lifecycle management.
- Accessor helpers that hide per-port XMAC/GMAC address calculations.

The header also bridges into core Linux subsystems:

- PCI: `struct pci_dev`, PCI config offsets, BAR-backed MMIO, and power/WOL-related config bits.
- Netdevice/NAPI: `struct net_device`, `struct napi_struct`, per-port rings and stats exposed through the implementation.
- DMA mapping: descriptors store split 64-bit DMA addresses, and ring elements preserve unmap information.
- PHY/MII: Broadcom and Marvell register constants support link negotiation, pause resolution, interrupts, LED control, and cable diagnostics.
- Wake-on-LAN: WOL register offsets and bit masks support link-change, magic-packet, and pattern-match programming.

## Risks

The header is register dense, so most risks are semantic rather than syntactic:

- Register address or bit-mask mistakes can silently program the wrong hardware block, especially because many enums contain adjacent one-bit controls with set/clear polarity pairs.
- `SK_REG`, `SK_XMAC_REG`, `SK_GMAC_REG`, `Q_ADDR`, and `RB_ADDR` are arithmetic macros. Callers must pass offsets in the intended order and unit; swapped arguments or queue-vs-offset confusion can target unrelated registers.
- Several definitions distinguish Genesis-only, Yukon-only, XMAC, GMAC, copper, fiber, Broadcom PHY, and Marvell PHY behavior. Using a valid constant on the wrong chip revision may still compile but produce device hangs or link failures.
- Descriptor structs encode hardware ABI layout. Field order, width, endian handling, and DMA address splitting must remain stable.
- Inline MMIO helpers do not serialize access. Callers must use `hw_lock`, `phy_lock`, NAPI exclusion, DMA barriers, and posted-write reads where needed.
- Flexible storage in `struct skge_hw` (`irq_name[]`) requires allocation with enough trailing space.

## Test and Build Signals

There are no standalone tests in this header. Useful validation signals are build and driver-integration oriented:

- A kernel build of the `skge` driver is the first signal that all constants, types, and inline helpers remain compatible with current kernel APIs.
- Sparse/checkpatch-style analysis is useful for MMIO pointer arithmetic, endian annotations in descriptor users, and address-space correctness, though this header itself has few annotations.
- Runtime smoke tests require actual supported hardware or emulation capable of MMIO/PCI behavior: probe, link up/down, RX/TX traffic, ring wraparound, MTU changes, WOL configuration, and suspend/resume.
- Hardware counters and interrupt paths should be checked after changes to `GM_*`, `XM_*`, `IS_*`, `Q_*`, or descriptor constants because the implementation will compile even when a mask is semantically wrong.

