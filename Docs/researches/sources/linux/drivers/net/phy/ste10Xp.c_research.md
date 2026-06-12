# Research: sources/linux/drivers/net/phy/ste10Xp.c

## Purpose
This file implements the STMicroelectronics STe101P and STe100P PHY drivers. It provides software reset during initialization and interrupt configuration/handling for autonegotiation complete, remote fault, and link-down events.

## Important APIs and data structures
The driver registers two `struct phy_driver` entries in `ste10xp_pdriver[]`. Shared callbacks are `ste10Xp_config_init()`, `ste10Xp_config_intr()`, `ste10Xp_handle_interrupt()`, plus generic suspend and resume.

Important registers are `MII_XCIIS` for interrupt/status, `MII_XIE` for interrupt enable, and `MII_XIE_DEFAULT_MASK` for the enabled event set.

## Control flow
Initialization reads `MII_BMCR`, sets `BMCR_RESET`, writes it back, then polls `MII_BMCR` until reset clears. Interrupt enable first acknowledges pending status by reading `MII_XCIIS`, then writes the default interrupt mask to `MII_XIE`. Interrupt disable writes zero to `MII_XIE` and then acknowledges pending status. The interrupt handler reads `MII_XCIIS`, calls `phy_error()` on read failure, ignores unrelated events, and triggers the phylib state machine for masked events.

## Dependencies
The file depends on Linux phylib, MII constants, interrupt return types, module infrastructure, and generic phylib suspend/resume helpers.

## Integration points
It integrates through `module_phy_driver()` and an MDIO device table for STe101P and STe100P IDs. Link-state processing after an interrupt is delegated to phylib.

## Risks
The reset loop has no explicit timeout, so a PHY that never clears `BMCR_RESET` could spin. Interrupt acknowledgement is status-register read based, so any variant with different clear-on-read behavior would need care. The default interrupt mask is shared across both PHY IDs.

## Test and build signals
Build signals are successful compilation as a phylib driver. Runtime signals include successful MDIO matching for `0x00061c50/0xfffffff0` and `0x1c040011/0xffffffff`, reset completion, interrupts firing for autoneg/link events, and stable suspend/resume through generic helpers.
