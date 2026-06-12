# Research: sources/linux/drivers/net/phy/amd.c

## Purpose

This file implements a compact phylib driver for AMD AM79C874 and Altima AC101L PHYs. It mainly provides interrupt acknowledgement, interrupt masking, and registration metadata for otherwise basic PHY operation.

## Important APIs/Data Structures

- `am79c_drivers[]` contains two `struct phy_driver` entries for `PHY_ID_AM79C874` and `PHY_ID_AC101L`.
- `am79c_ack_interrupt()` clears pending status by reading `MII_BMSR` and the vendor interrupt register `MII_AM79C_IR`.
- `am79c_config_intr()` enables or disables link and autoneg-complete interrupt sources.
- `am79c_handle_interrupt()` checks link-down and autoneg-done status bits before calling `phy_trigger_machine()`.

## Control Flow

Module registration installs both PHY IDs through `module_phy_driver()`. `config_init` is a no-op. When interrupts are enabled, the driver acknowledges any stale status, writes the interrupt-enable mask, and later handles only relevant interrupt status bits. When interrupts are disabled, it writes zero to the interrupt register and acknowledges any remaining condition.

## Dependencies

The driver depends on standard phylib and MII register definitions. It does not use private state, firmware, device properties, or nonstandard subsystem hooks.

## Integration Points

Integration is through phylib driver matching and the PHY interrupt path. Generic phylib handles ordinary link configuration and status for these basic PHYs, while this file supplies vendor-specific interrupt behavior.

## Risks

The interrupt register is used for both status and control semantics, so write masks and read-to-clear behavior must match the hardware. The driver only triggers on link-down and autoneg-done bits; other device-specific events are intentionally ignored.

## Test/Build Signals

Build signal is `CONFIG_AMD_PHY` producing `amd.o`. Runtime signals include successful MDIO matching for IDs masked by `0xfffffff0`, interrupt masking/unmasking without stuck interrupts, and phylib state-machine wakeups on link or autoneg events.
