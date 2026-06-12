# Research: sources/linux/drivers/net/mdio/mdio-mscc-miim.c

## Purpose
Provides the Microsemi/Microchip MIIM MDIO controller driver and an exported setup helper for related switch drivers.

## Important APIs/Data Structures
`struct mscc_miim_dev` stores command/status regmap, optional PHY-control regmap, match data, clock, and frequency. Exports `mscc_miim_setup`, which allocates and initializes a `mii_bus` around a supplied regmap.

## Control Flow
Probe resets the switch block, creates MIIM and optional PHY regmaps from resources, calls `mscc_miim_setup`, installs match-specific PHY reset info, enables the optional clock, sets the MIIM prescaler from `clock-frequency`, and registers OF PHYs. Reads wait for pending clear, issue a read command, wait for busy clear, read data, and optionally treat hardware read-error bits as `-EIO`. Writes issue a command after pending clear. Reset toggles match-specific PHY reset bits when available.

## Dependencies
Depends on regmap, Ocelot resource helpers, OF MDIO, optional reset and clock controls, iopoll, and PHYLIB.

## Integration Points
Matched by `mscc,ocelot-miim` and `microchip,lan966x-miim`. The exported `mscc_miim_setup` lets other drivers create compatible MIIM buses over existing regmaps.

## Risks
Clock-frequency requires an actual clock. Read-error behavior is configurable; ignoring errors may hide absent PHYs while enforcing errors can break unusual devices. PHY reset timing includes a fixed 500 ms delay.

## Test/Build Signals
Build under `CONFIG_MDIO_MSCC_MIIM`. Runtime signals include successful regmap creation, prescaler programming, OF PHY registration, exported helper link success, and predictable read-error behavior for absent devices.
