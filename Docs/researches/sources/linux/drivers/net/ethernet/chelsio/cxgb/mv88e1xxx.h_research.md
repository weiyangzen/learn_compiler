# Research: sources/linux/drivers/net/ethernet/chelsio/cxgb/mv88e1xxx.h

## Purpose

`mv88e1xxx.h` defines Marvell 88E1xxx copper PHY register numbers and bit masks for the cxgb PHY implementation in `mv88e1xxx.c`. It extends standard MII definitions with 1000Base-T control/status bits, PHY-specific interrupt bits, vendor register offsets, crossover and downshift fields, and PHY-specific status decoding helpers.

## Important APIs/Data Structures

- Compatibility definitions for `BMCR_SPEED1000`, `ADVERTISE_PAUSE`, and `ADVERTISE_PAUSE_ASYM` protect older include environments.
- `MII_GBCR` and `MII_GBSR` identify the 1000Base-T control/status registers.
- `GBCR_*` and `GBSR_*` masks describe gigabit advertisement, master/slave configuration, link-partner capability, and fault state.
- `MV88E1XXX_INTR_*` masks describe PHY interrupt causes such as link change, autonegotiation done/error, speed/duplex change, downshift, FIFO errors, symbol errors, and false carrier.
- `MV88E1XXX_*_REGISTER` constants name vendor-specific registers 16 through 30.
- `V_PSCR_MDI_XOVER_MODE()` and `G_PSCR_MDI_XOVER_MODE()` manage crossover mode.
- `V_DOWNSHIFT_ENABLE`, `V_DOWNSHIFT_CNT()`, and `G_DOWNSHIFT_CNT()` manage downshift behavior.
- `V_PSSR_*` and `G_PSSR_*` decode link, resolved status, pause, duplex, speed, cable length, and fault bits from the PHY-specific status register.

## Control Flow

This header is consumed by `mv88e1xxx.c` when it configures reset, autonegotiation, advertisement, manual speed/duplex, crossover, downshift, interrupts, and link-status reporting. There is no local executable flow.

## Dependencies

The header depends on conventional Linux MII constants being present through including source files. It is specifically tailored to Marvell PHYs and is not a generic MII register definition.

## Integration Points

- `mv88e1xxx.c` uses the register constants for every MDIO read/write it performs.
- `cxgb2.c` reaches this file indirectly through the PHY operation table and link-setting ethtool paths.
- ELMER0 interrupt routing complements the PHY interrupt bits defined here.

## Risks

Vendor register layouts are PHY-family-specific; applying these masks to a different PHY can misconfigure link, interrupts, or downshift. Some names use raw `V_` masks without a separate `F_` alias, so maintainers must know whether a macro returns a mask or an encoded value. The PHY-specific speed encoding is converted manually in `mv88e1xxx.c`, so future speed additions would require coordinated changes.

## Test/Build Signals

Compile-time signals are macro availability for `mv88e1xxx.c`. Runtime confidence comes from successful autonegotiation, correct pause/speed/duplex reporting, interrupt delivery on link changes, manual speed/duplex behavior at supported rates, and downshift/crossover operation on copper ports.
