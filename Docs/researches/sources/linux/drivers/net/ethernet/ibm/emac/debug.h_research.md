# Research: sources/linux/drivers/net/ethernet/ibm/emac/debug.h

## Purpose

`debug.h` centralizes conditional debug logging macros for the IBM EMAC driver family. It allows EMAC, MAL, ZMII, and RGMII files to compile debug calls away unless `CONFIG_IBM_EMAC_DEBUG` is enabled.

## Important APIs/Data Structures

- `DBG_LEVEL` is set from `CONFIG_IBM_EMAC_DEBUG`.
- `EMAC_DBG()` formats debug messages with a subsystem tag and the device-tree node pointer.
- `DBG`, `MAL_DBG`, `ZMII_DBG`, and `RGMII_DBG` are level-one logging macros.
- `DBG2`, `MAL_DBG2`, `ZMII_DBG2`, and `RGMII_DBG2` are level-two variants, but level two is not enabled by the boolean Kconfig path shown here.
- `NL` supplies a newline only in active debug builds.

## Control Flow

There is no runtime control flow beyond macro expansion. With debug disabled, most macros compile to `((void)0)`. With debug enabled, callers emit `printk(KERN_DEBUG ...)` messages that include the associated OF node.

## Dependencies

The file includes `linux/init.h` and `core.h`, relying on `struct emac_instance`-like objects with `ofdev->dev.of_node` for formatting. It is included by core and bridge/MAL sources.

## Integration Points

Debug macros are sprinkled through register programming, polling, attach/detach, MDIO, and reset paths. They are intended for low-level bring-up and failure diagnosis without changing call sites across the EMAC subsystem.

## Risks

The macro signatures are inconsistent in disabled form for some macros compared with enabled form, so unusual call patterns could hide compile issues depending on Kconfig. Because `EMAC_DBG()` assumes an `ofdev` member, it is only safe for driver-private objects that follow that convention.

## Test/Build Signals

Build with and without `CONFIG_IBM_EMAC_DEBUG` is the primary signal. A debug build should produce subsystem-prefixed messages for probe, MDIO, polling, speed changes, and reset paths without changing runtime behavior.
