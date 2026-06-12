# Research: sources/linux/drivers/net/ethernet/faraday/Kconfig

## Purpose
This Kconfig file defines the Faraday Ethernet vendor menu and two selectable Faraday MAC drivers: FTMAC100 10/100 and FTGMAC100 Gigabit.

## Important APIs/Data Structures
- `config NET_VENDOR_FARADAY` gates Faraday Ethernet device options, defaults to yes, and depends on `ARM || COMPILE_TEST`.
- `config FTMAC100` selects the older 10/100 controller, depends on `ARM || COMPILE_TEST` and not `64BIT || BROKEN`, and selects `MII`.
- `config FTGMAC100` selects the Gigabit controller, depends on `ARM || COMPILE_TEST` and not `64BIT || BROKEN`, and selects `PHYLIB`, `FIXED_PHY`, `CRC32`, plus `MDIO_ASPEED` on `MACH_ASPEED_G6`.

## Control Flow
There is no runtime control flow. The vendor option controls menu visibility, and each driver option controls whether its Makefile object is included as built-in or module.

## Dependencies
- Architecture or compile-test availability gates the vendor and drivers.
- FTGMAC100 requires PHYLIB and fixed PHY support because the driver supports normal PHYs, fixed links, and NCSI fixed PHY registration.
- The 64-bit exclusion marks unresolved 64-bit support as broken.

## Integration Points
- `faraday/Makefile` consumes `CONFIG_FTGMAC100` and `CONFIG_FTMAC100`.
- `ftgmac100.c` implements the FTGMAC100 option researched in this group.
- The Aspeed-specific MDIO selection supports AST2600 platform integration.

## Risks
- The `!64BIT || BROKEN` dependency prevents normal 64-bit enablement even under compile testing unless broken configs are allowed.
- Vendor default yes exposes these options broadly on ARM-style configurations.
- Missing selected dependencies would break driver build or runtime PHY attachment.

## Test/Build Signals
- Test `CONFIG_FTGMAC100=y/m` and `CONFIG_FTMAC100=y/m` under ARM and COMPILE_TEST builds.
- Confirm FTGMAC100 builds with PHYLIB, FIXED_PHY, and CRC32 selected.
- On `MACH_ASPEED_G6`, verify `MDIO_ASPEED` selection is present for AST2600 systems.
