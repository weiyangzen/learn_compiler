# Research: sources/linux/drivers/net/dsa/mv88e6xxx/serdes.c

## Purpose

This file implements SerDes helper logic for mv88e6xxx chips. It provides PCS state decoding for phylink, maps logical ports to SerDes lane addresses, exposes SerDes ethtool statistics and register dumps, and maps SerDes interrupts through the global2 IRQ domain.

## Important APIs and Data Structures

- `mv88e6xxx_pcs_decode_state()` converts BMSR/LPA/vendor status register values into `struct phylink_link_state`.
- Lane mapping helpers include `mv88e6341_serdes_get_lane()`, `mv88e6390_serdes_get_lane()`, `mv88e6390x_serdes_get_lane()`, and `mv88e6393x_serdes_get_lane()`.
- Stats helpers include `mv88e6352_serdes_get_sset_count()`, `mv88e6352_serdes_get_strings()`, `mv88e6352_serdes_get_stats()`, `mv88e6390_serdes_get_sset_count()`, `mv88e6390_serdes_get_strings()`, and `mv88e6390_serdes_get_stats()`.
- Register dump helpers include `mv88e6352_serdes_get_regs_len()`, `mv88e6352_serdes_get_regs()`, `mv88e6390_serdes_get_regs_len()`, and `mv88e6390_serdes_get_regs()`.
- Static stat descriptor arrays define ethtool names and hardware register locations.

## Control Flow

PCS decode first rejects failed BMSR link, then uses vendor status to determine link, autonegotiation completion, duplex, pause flags, and speed. If speed/duplex is unresolved but link is up for non-SGMII modes, it treats the condition as autonegotiation bypass and assigns full-duplex 1G or 2.5G. Lane mapping switches on port number and cached `chip->ports[port].cmode`, returning a lane address only when the configured mode uses SerDes.

Stats and register dump flows first verify that a port has an applicable SerDes lane. They then read either paged PHY registers for 6352-style SerDes or clause 45 PHYXS registers for 6390-style SerDes. The 6352 stats accumulate values in `chip->ports[port].serdes_stats`, while 6390 stats read wide counters directly.

## Dependencies

The file depends on Linux interrupt, irqdomain, and MII helpers plus internal `chip.h`, `global2.h`, `phy.h`, `port.h`, and `serdes.h`. It calls PHY access helpers such as `mv88e6xxx_phy_page_read()` and `mv88e6xxx_phy_read_c45()`, global2 scratch helpers, ethtool string helpers, and IRQ domain mapping.

## Integration Points

Chip operation tables select the lane and stats helpers through SerDes callbacks. Phylink PCS implementations use `mv88e6xxx_pcs_decode_state()`. Ethtool stats and register dump paths consume the count/string/get functions. IRQ setup uses `mv88e6352_serdes_irq_mapping()` and `mv88e6390_serdes_irq_mapping()`.

## Risks

Lane mapping depends on `chip->ports[port].cmode`; stale CMODE cache can make SerDes unavailable or map the wrong lane. The 6390x lane sharing rules are complex because ports 2-7 can borrow lanes from ports 9 and 10. PCS decode must match interface mode, especially 1000BASE-X versus 2500BASE-X. Statistic reads return zero on read errors, which can mask hardware access problems except for logged errors.

## Test and Build Signals

Build coverage validates all referenced constants and helper prototypes. Runtime signals include correct phylink link state for SGMII/1000BASE-X/2500BASE-X modes, ethtool SerDes stats appearing only on valid SerDes ports, successful `ethtool -d` register dumps, and correct SerDes IRQ delivery.
