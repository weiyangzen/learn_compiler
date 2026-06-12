# Research: sources/linux/drivers/net/ethernet/aeroflex/greth.h

## Purpose
This header defines GRETH register bits, descriptor bits, ring sizes, buffer sizing, and the private state structures used by the GRETH Ethernet driver.

## Important APIs/Data Structures
- Control/status constants include reset, MII busy/valid bits, duplex/speed/gigabit controls, interrupt enables, multicast enable, and EDCL duplex-disable support.
- TX and RX descriptor constants define enable, wrap, interrupt, length, checksum, and error status bits.
- Ring constants set 128 TX descriptors, 128 RX descriptors, 2048-byte buffers, and page-derived buffer counts.
- `struct greth_regs` describes the device register block.
- `struct greth_bd` describes a buffer descriptor with address and status.
- `struct greth_private` stores skb arrays, DMA buffer pointers, descriptor ring pointers and physical addresses, indices, IRQ, device/netdev pointers, NAPI, lock, MDIO bus, link state, message level, PHY address, and hardware capability flags.

## Control Flow
The header has no executable control flow. Its constants and structures are consumed by `greth.c` during probe, reset, ring setup, packet TX/RX, interrupt handling, MDIO transactions, multicast filtering, and remove cleanup.

## Dependencies
The structures rely on kernel networking, DMA, NAPI, MDIO, and device types such as `struct sk_buff`, `struct device`, `struct net_device`, `struct napi_struct`, `spinlock_t`, `struct mii_bus`, and `dma_addr_t`.

## Integration Points
This header is private to the GRETH driver. It defines the software contract for the GRETH hardware register block and descriptor format used by MMIO and DMA operations in `greth.c`.

## Risks
Wrong bit definitions or descriptor masks can break hardware reset, interrupt delivery, packet ownership, checksum offload, or multicast filtering. Buffer and descriptor ring sizing affects DMA allocation assumptions in `greth.c`; the source allocates 1024 bytes for descriptor rings, matching 128 descriptors times 8 bytes.

## Test/Build Signals
Build signals are successful inclusion by `greth.c` and matching structure sizes for descriptor allocation assumptions. Runtime validation comes from successful reset, MDIO transactions, descriptor ring operation, link setup, and TX/RX traffic on both 10/100 and gigabit hardware.
