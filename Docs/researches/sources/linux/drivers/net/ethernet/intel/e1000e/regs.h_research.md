# Research: sources/linux/drivers/net/ethernet/intel/e1000e/regs.h

## Purpose
`regs.h` defines the e1000e MMIO register map and register-indexing macros used throughout the driver. It covers device control/status, interrupts, DMA descriptor rings, receive address tables, statistics counters, PCIe/firmware synchronization, RSS, wake management, timestamping, and selected PHY-related register aliases.

## Important APIs and Data Structures
- This file is macro-only; important definitions include fixed offsets such as `E1000_CTRL`, `E1000_STATUS`, `E1000_MDIC`, `E1000_MANC`, and `E1000_TIMINCA`.
- Queue register macros include `E1000_RDBAL(_n)`, `E1000_RDBAH(_n)`, `E1000_RDLEN(_n)`, `E1000_RDH(_n)`, `E1000_RDT(_n)`, `E1000_RXDCTL(_n)`, and their Tx equivalents.
- Receive filtering and address macros include `E1000_RAL(_i)`, `E1000_RAH(_i)`, `E1000_SHRAL(_i)`, `E1000_SHRAH(_i)`, `E1000_MTA`, and `E1000_VFTA`.
- Timestamp registers include `E1000_TSYNCRXCTL`, `E1000_TSYNCTXCTL`, SYSTIM, TX/RX stamp registers, and platform/system cross timestamp registers.
- `I82579_DFT_CTRL` aliases an encoded PHY register, bridging the MMIO register header with PHY register encoding.

## Control Flow
No executable control flow exists here. The conditional queue macros encode hardware generations where queues 0-3 use one stride/range and higher queues use another range. Callers pass these offsets into `er32()`/`ew32()` style accessors, so these macros directly shape the register access paths used by netdev, interrupt, stats, PHY, RSS, and PTP code.

## Dependencies
- Requires include guards only, but some trailing PHY aliases depend on PHY encoding macros visible through the driver include order.
- Consumed by `e1000.h` and most e1000e implementation files through register access wrappers.
- Hardware bit definitions for fields inside these registers live in companion headers such as `defines.h` and `phy.h`.

## Integration Points
- `phy.c` uses `E1000_MDIC`, `E1000_CTRL`, `E1000_PHY_CTRL`, `E1000_KMRNCTRLSTA`, and management/reset registers.
- `ptp.c` uses timestamp and time-increment registers.
- Netdev, ethtool, interrupt, statistics, NVM, manageability, and MAC files use the DMA, filter, stats, interrupt, and firmware synchronization registers.

## Risks
- Register offset mistakes are high impact because they redirect MMIO reads/writes to unrelated hardware state.
- Queue macros encode range splits; changing them can break multi-queue devices while leaving queue 0 tests passing.
- Some offsets alias by design, such as future extended and flow-control registers, so users must pair them with the correct hardware generation.
- This header has little compile-time type safety because all offsets are preprocessor constants.

## Test and Build Signals
- Build coverage catches missing macro names but not incorrect numeric offsets.
- Runtime signals include successful device probe, interrupts, ring initialization, statistics reads, RSS configuration, PHY access through MDIC, WOL, and PTP timestamping.
- Register dump paths and ethtool self-tests can expose offset drift indirectly.
