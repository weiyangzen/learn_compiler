# Research: sources/linux/drivers/net/phy/cicada.c

## Purpose

This file is the phylib driver for Cicada Cis8201 and Cis8204 Gigabit PHYs, also known as Vitesse VSC8201 family devices. It initializes extended control/status registers and implements interrupt mask, acknowledge, and dispatch handling for speed, link, and duplex changes.

## Important APIs/Data Structures

- `MII_CIS8201_EXT_CON1` and `MII_CIS8201_AUX_CONSTAT` are initialized by `cis820x_config_init()`.
- `MII_CIS8201_IMASK` controls interrupt enable/masking for status, speed, link, and duplex changes.
- `MII_CIS8201_ISTAT` reports pending interrupt status.
- `cis820x_driver[]` registers Cis8201 and Cis8204 entries with common callbacks.

## Control Flow

- `.config_init` writes default values into auxiliary control/status and extended control register 1.
- Interrupt enable first acknowledges current status by reading `ISTAT`, then writes `IMASK_MASK` to enable the selected interrupt group.
- Interrupt disable writes zero to the mask register and then acknowledges pending status.
- The interrupt handler reads `ISTAT`, returns `IRQ_NONE` if no relevant mask bits are set, and otherwise calls `phy_trigger_machine()`.

## Dependencies

- Linux phylib and module infrastructure.
- Standard MII register access through `phy_read()` and `phy_write()`.

## Integration Points

- phylib binds by MDIO IDs `0x000fc410` and `0x000fc440`.
- Generic phylib handles autonegotiation and status outside the driver-specific initialization and interrupt handling.
- The driver participates in normal PHY interrupt-driven state updates through `.config_intr` and `.handle_interrupt`.

## Risks

- Interrupt status and mask bits share the same high-nibble pattern; changing masks can accidentally ignore valid speed/link/duplex events.
- The file includes many legacy headers not directly used by the current logic; cleanup should verify no build-configuration dependency is hidden.
- Both PHY IDs use identical init values, so hardware revisions needing distinct defaults would require a split path.

## Test/Build Signals

- Build signal: successful module build and MDIO alias generation from `MODULE_DEVICE_TABLE`.
- Runtime signal: initial register writes should succeed and link/speed/duplex interrupts should trigger phylib state transitions.
- Negative signal: with interrupts disabled, pending status should be acknowledged but not trigger the state machine.
