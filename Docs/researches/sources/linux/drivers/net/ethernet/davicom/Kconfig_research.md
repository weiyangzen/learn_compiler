# Research: sources/linux/drivers/net/ethernet/davicom/Kconfig

## Purpose
This Kconfig file exposes the Davicom Ethernet vendor menu and build options for DM9000 parallel-bus and DM9051 SPI Ethernet controllers.

## Important APIs/Data Structures
- `NET_VENDOR_DAVICOM` controls visibility of Davicom driver choices.
- `DM9000` enables the DM9000 driver for supported architectures or `COMPILE_TEST`, selecting `CRC32` and `MII`.
- `DM9000_FORCE_SIMPLE_PHY_POLL` optionally forces NSR LinkStatus polling for internal-PHY DM9000 setups.
- `DM9051` enables the SPI DM9051 driver, depending on `SPI` and selecting `CRC32`, `MDIO`, `PHYLIB`, and `REGMAP_SPI`.

## Control Flow
The vendor boolean gates the nested driver choices. Each tristate controls object inclusion through the Davicom Makefile.

## Dependencies
Depends on Kconfig, architecture/SPI availability, and networking support selected elsewhere. The selected subsystems correspond to checksum, MII/MDIO, phylib, and regmap support needed by the drivers.

## Integration Points
`CONFIG_DM9000` and `CONFIG_DM9051` feed `drivers/net/ethernet/davicom/Makefile`, which builds `dm9000.o` and `dm9051.o`.

## Risks
The simple PHY poll option is explicitly unsuitable for external PHY configurations. Relaxing architecture or SPI dependencies without driver support could create broken builds or unusable runtime configs.

## Test/Build Signals
Kconfig visibility plus successful builds for `DM9000=m/y` and `DM9051=m/y` validate this file. Runtime module names are documented as `dm9000` and `dm9051`.
