# Research: sources/linux/drivers/net/ethernet/seeq/ether3.h

## Purpose
- Defines the register offsets, command/status/configuration bits, packet header bits, local buffer memory layout, and private data structures for the Acorn/ANT Ether3 driver.
- Provides the low-level hardware vocabulary used by `ether3.c`.

## Important APIs/Data Structures
- `priv(dev)` maps a netdev to `struct dev_priv`.
- Register macros such as `REG_COMMAND`, `REG_STATUS`, `REG_CONFIG1`, `REG_CONFIG2`, `REG_BUFWIN`, `REG_RECVPTR`, `REG_TRANSMITPTR`, and `REG_DMAADDR` derive MMIO addresses from `priv(dev)->seeq`.
- Command bits control interrupt enables/acks, DMA/RX/TX on/off, and FIFO read/write direction.
- Config bits select buffer/status banks, address PROM, local buffer memory, receive filtering, DMA burst behavior, byte swap, CRC/error handling, loopback, LED/control output, and reset.
- TX/RX header/status macros describe local buffer descriptors and completion/error bits.
- `struct dev_priv` stores mapped base/SEEQ addresses, cached register values, TX/RX ring pointers, LED timer, owning netdev, and a broken-hardware flag.
- `struct ether3_data` stores card name and SEEQ base offset for Ether3/EtherB variants.

## Control Flow
- This header has no executable control flow; `ether3.c` uses its macros during probe, open, close, transmit, receive, interrupt, timeout, and remove paths.
- Cached register fields in `struct dev_priv::regs` are updated by the driver before being written to the hardware registers defined here.

## Dependencies
- Assumes `struct net_device`, `netdev_priv()`, `struct timer_list`, and `void __iomem` are available through including source files.
- Encodes hardware-specific register spacing and local buffer layout for SEEQ NQ8005-like Ether3 cards.

## Integration Points
- Consumed only by the Ether3 source file in this work item.
- The TX/RX buffer constants divide 64 KiB of local buffer memory into a TX area from `0x0000` to `0x6000` and RX area from `0x6000` to `0x10000`.
- `MAX_TXED` and `MAX_TX_BUFFERED` guide software TX ring fullness logic in `ether3_sendpacket()`.

## Risks
- Register macros depend on a local variable or parameter named `dev`; they are concise but easy to misuse outside the established pattern.
- Pointer and buffer layout constants are hard-coded; changing card variants or buffer partitioning requires coordinated driver changes.
- Some definitions represent chip features not present on SEEQ8004, so callers must know which hardware variant is active.

## Test/Build Signals
- Build failures in `ether3.c` catch most macro or private-structure drift.
- Runtime signals include correct register access during bus-width probing, successful RAM tests using `TX_START`/`RX_START`/`RX_END`, and TX/RX descriptor status bits changing as expected.
