# Research: sources/linux/drivers/net/phy/qsemi.c

## Purpose
`qsemi.c` is a small phylib driver for the Quality Semiconductor QS6612 PHY, historically used on the RPX CLLF board. It handles initial de-isolation and QS6612-specific interrupt masking/acknowledgement.

## Important APIs/Data Structures
- QS6612 register macros define mode/control, factory test, misc control, interrupt source/mask, and 100BaseTx PHY control registers.
- `qs6612_config_init()` writes the PHY control register to bring the PHY out of its isolated power-up state.
- `qs6612_ack_interrupt()` clears interrupt sources by reading the QS6612 ISR plus standard `MII_BMSR` and `MII_EXPANSION`.
- `qs6612_config_intr()` enables or disables interrupt bits using `MII_QS6612_IMR_INIT`.
- `qs6612_handle_interrupt()` filters interrupts, acknowledges them, and triggers the phylib state machine.
- The `qs6612_driver` table registers PHY ID `0x00181440` with mask `0xfffffff0`.

## Control Flow
On probe through phylib registration, config-init writes the control value needed for operation. When interrupts are enabled, pending sources are acknowledged before the mask register is programmed; when disabled, the mask is cleared and leftover sources are acknowledged. Interrupt handling reads ISR, ignores unrelated interrupts, clears non-self-clearing source bits through the acknowledgement sequence, and calls `phy_trigger_machine()`.

## Dependencies
- Uses generic kernel module, interrupt, MII, ethtool, netdevice, and phylib headers.
- Uses standard phylib helpers `phy_read()`, `phy_write()`, `phy_error()`, `phy_trigger_machine()`, and `module_phy_driver()`.

## Integration Points
- Registers as an MDIO PHY driver via `module_phy_driver()` and `MODULE_DEVICE_TABLE(mdio, ...)`.
- Provides phylib callbacks for configuration and interrupt handling only; generic phylib behavior supplies the rest of the PHY state machine.

## Risks
- The config-init control value is based on old/preliminary documentation and sets reserved bits; hardware compatibility should be verified on actual QS6612 boards.
- The interrupt source register is not self-clearing, so missing the BMSR/EXPANSION reads can leave interrupts asserted.
- The driver is minimal and lacks modern features such as cable test, WoL, EEE, or stats.

## Test/Build Signals
- Build coverage requires the driver's Kconfig symbol from the surrounding PHY build system.
- Runtime signals include successful de-isolation, clean interrupt enable/disable, no interrupt storms, and link state transitions through phylib on QS6612 hardware.
