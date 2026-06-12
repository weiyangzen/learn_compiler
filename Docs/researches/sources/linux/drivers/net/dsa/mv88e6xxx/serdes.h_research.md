# Research: sources/linux/drivers/net/dsa/mv88e6xxx/serdes.h

## Purpose

This header defines mv88e6xxx SerDes lane addresses, PCS/interrupt/status register constants, operation prototypes, and inline wrappers. It is the shared SerDes contract for PCS, phylink, ethtool, and IRQ integration.

## Important APIs and Data Structures

- Constants identify 6352, 6341, 6390, and 6393x SerDes lanes and registers.
- Status bits such as `MV88E6390_SGMII_PHY_STATUS_*` drive PCS state decoding.
- Prototypes expose lane mapping, IRQ mapping, ethtool stat, and register dump helpers.
- `mv88e6xxx_serdes_get_lane()` and `mv88e6xxx_serdes_irq_mapping()` inline wrappers dispatch through `chip->info->ops`.
- External PCS ops declarations expose family-specific PCS operation tables.

## Control Flow

The header has only inline dispatch flow. If a chip lacks a SerDes lane callback, `mv88e6xxx_serdes_get_lane()` returns `-EOPNOTSUPP`; if it lacks an IRQ mapping callback, `mv88e6xxx_serdes_irq_mapping()` returns 0.

## Dependencies

It includes `chip.h` and forward declares `struct phylink_link_state`. It relies on Linux MDIO/MII constants and bit macros being available through the include chain used by implementation files.

## Integration Points

`serdes.c` implements most declared helpers. PCS modules, chip operation tables, phylink paths, and ethtool paths include this header to access SerDes functionality.

## Risks

Register constants are family-specific and sometimes overlap by address but not meaning. Incorrect callback selection or stale constants could decode link state incorrectly or program wrong interrupt masks. Inline fallback behavior can make absent SerDes support look like a nonfatal missing lane.

## Test and Build Signals

Compilation across mv88e6xxx chip families is the main build signal. Runtime verification comes from phylink mode tests, SerDes interrupt tests, and ethtool stats/register dump checks on supported hardware.
