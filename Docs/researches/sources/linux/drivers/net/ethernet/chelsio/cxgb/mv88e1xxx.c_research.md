# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/mv88e1xxx.c

## Purpose

`mv88e1xxx.c` implements the `cphy`/`gphy` hooks for Marvell 88E1xxx copper PHYs used by cxgb boards. It covers PHY reset, MDIO bit helpers, interrupt routing through the PHY and ELMER0, speed/duplex forcing, autonegotiation, advertisement, crossover/downshift configuration, loopback, link status decoding, and PHY object creation.

## Important APIs/Data Structures

- `CROSSOVER_MDI`, `CROSSOVER_MDIX`, and `CROSSOVER_AUTO` are vendor crossover mode values.
- `INTR_ENABLE_MASK` selects the interrupt causes enabled for this PHY family.
- `mdio_set_bit()` and `mdio_clear_bit()` perform common read-modify-write operations on PHY registers.
- `mv88e1xxx_reset()` asserts `BMCR_RESET` and polls for completion.
- `mv88e1xxx_interrupt_*()` methods program PHY interrupt enable/status and ELMER0 external interrupt bits.
- `mv88e1xxx_set_speed_duplex()`, `mv88e1xxx_autoneg_enable()`, `mv88e1xxx_autoneg_disable()`, `mv88e1xxx_autoneg_restart()`, and `mv88e1xxx_advertise()` implement link configuration.
- `mv88e1xxx_get_link_status()` decodes pause, speed, duplex, and link from the vendor status register.
- `mv88e1xxx_ops` is the `struct cphy_ops` table exported to the generic PHY layer.
- `mv88e1xxx_phy_create()` allocates and initializes the `struct cphy`, applies 88E1111 EMI settings, enables downshift, and programs LEDs for T2.
- `t1_mv88e1xxx_ops` is the exported `struct gphy` family hook table.

## Control Flow

Creation allocates the PHY, initializes the common cphy wrapper, applies board/PHY-specific tuning, and returns it to the adapter setup path. Link configuration enters through cphy operations: autonegotiation mode adjusts crossover behavior, advertisement writes both gigabit and base MII advertisement registers, and forced speed/duplex writes BMCR while keeping autonegotiation enabled for 1Gbps. Interrupt handling loops until the masked cause register is clear, updates cached PHY state for link and autonegotiation readiness, and reports a link-change cause when link resolution is complete or link drops.

## Dependencies

The file includes `common.h`, `mv88e1xxx.h`, `cphy.h`, and `elmer0.h`. It depends on simple MDIO helpers, cphy initialization, adapter board information, adapter type predicates, Linux MII constants, ELMER0 TPI access, and netdev allocation/free context.

## Integration Points

- `cxgb2.c` reaches this code via PHY operations during interface open, ethtool link setting changes, MII ioctl handling, and link-change reporting.
- ELMER0 external interrupt bits bridge PHY interrupt pins into the adapter interrupt path.
- `mv88e1xxx.h` provides all vendor register constants used here.
- Link state and flow-control results feed the generic link management and MAC programming paths.

## Risks

Interrupt clear/enable code uses board-generation-specific ELMER0 bits, so multiport T2 handling must preserve the correct mask. Manual speed/duplex support disallows true forced 1Gbps because autonegotiation is mandatory. The interrupt handler's link-up test appears to read a vendor status register but checks `MV88E1XXX_INTR_LINK_CHNG`, an interrupt mask, which is a fragile coupling and could misread link state if bit definitions differ. MDIO helper return values are mostly ignored.

## Test/Build Signals

Build signals include a complete `cphy_ops` table and exported `t1_mv88e1xxx_ops`. Runtime signals include successful PHY reset polling, ethtool speed/duplex/autoneg changes, valid advertised capabilities, link-change interrupts clearing without loops, accurate pause/speed/duplex reporting, and stable copper link after downshift/crossover changes.
