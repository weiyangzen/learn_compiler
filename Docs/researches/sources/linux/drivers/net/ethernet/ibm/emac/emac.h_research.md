# Research: sources/linux/drivers/net/ethernet/ibm/emac/emac.h

## Purpose

`emac.h` defines the memory-mapped EMAC register layout and bit fields used by the IBM PowerPC 4xx on-chip Ethernet MAC driver.

## Important APIs/Data Structures

- `struct emac_regs` models common EMAC registers plus unions for EMAC4 and EMAC4SYNC register variants.
- `EMAC_MR0_*`, `EMAC_MR1_*`, `EMAC_TMR*`, `EMAC_RMR_*`, `EMAC_ISR_*`, and `EMAC_STACR_*` encode reset, TX/RX enable, speed/duplex, FIFO, receive mode, interrupt, and MDIO management fields.
- `EMAC4_*` and `EMACX_STACR_*` constants cover later hardware variants and alternate STACR command encoding.
- `EMAC_TX_*` and `EMAC_RX_*` constants describe EMAC-specific descriptor status/control bits layered on top of MAL descriptors.
- `EMAC_IS_BAD_TX`, `EMAC_IS_BAD_TX_TAH`, and `EMAC_BAD_RX_MASK` define error masks used by TX/RX poll paths.

## Control Flow

This header has no executable flow. `core.c` uses it to program reset and enable sequencing, configure speed and FIFO modes, calculate receive filters, issue MDIO reads/writes through STACR, enable interrupt sources, and decode descriptor/IRQ error status.

## Dependencies

It depends only on basic Linux types and PHY interface definitions. The register structure assumes big-endian MMIO access through helpers such as `in_be32()` and `out_be32()` in the C files.

## Integration Points

The definitions are consumed by the core EMAC driver, PHY MDIO logic, TAH checksum handling, and ethtool register dumping. The layout is part of the implicit ABI between the driver and hardware manuals for EMAC, EMAC4, and EMAC4SYNC.

## Risks

Incorrect register offsets or bit masks can cause destructive hardware programming errors. The unions for EMAC4 and EMAC4SYNC require `core.c` to select offsets based on feature flags. Descriptor error masks differ when TAH is present, so reusing the wrong mask can over-report or miss errors. STACR variants are especially fragile because MDIO timeouts and PHY detection depend on them.

## Test/Build Signals

Successful compile verifies symbol availability, but runtime hardware is required for meaningful validation. Signals include clean EMAC reset, successful MDIO transactions, correct link speed programming, expected interrupt accounting, RX/TX descriptor processing, and readable ethtool register dumps.
