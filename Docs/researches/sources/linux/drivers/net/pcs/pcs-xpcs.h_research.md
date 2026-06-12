# Research: sources/linux/drivers/net/pcs/pcs-xpcs.h

## Purpose
This private XPCS header defines vendor register constants, the internal `struct dw_xpcs`, XPCS clock indices, and helper prototypes shared by the XPCS core, platform front-end, and vendor quirk files.

## Important APIs/Data Structures
- Register constants cover vendor PCS/MII control, status, autonegotiation, EEE, polarity, reset, USXGMII, and Clause 37/73 fields.
- `DW_XPCS_INFO_DECLARE()` defines static `struct dw_xpcs_info` descriptors for platform data.
- `enum dw_xpcs_clock` names optional core and pad clocks.
- `struct dw_xpcs` stores identified PCS/PMA info, descriptor, MDIO device, clocks, phylink PCS, current interface, reset flag, and EEE multiplier.
- Helper prototypes expose raw MDIO read/write/modify, vendor PCS access, NXP PMA callbacks, and WangXun mode switching.

## Control Flow
The header has no executable flow. Its constants and prototypes shape how `pcs-xpcs.c`, `pcs-xpcs-plat.c`, `pcs-xpcs-nxp.c`, and `pcs-xpcs-wx.c` coordinate.

## Dependencies
It includes Linux bit helpers and public `linux/pcs/pcs-xpcs.h` for public IDs and `struct dw_xpcs_info`.

## Integration Points
The XPCS platform driver uses `DW_XPCS_INFO_DECLARE()` for OF match data. The core uses register constants and helper prototypes for configuration. Vendor files use the same helper prototypes to program PMA-specific registers.

## Risks
Incorrect register masks or shared structure fields would affect all XPCS variants. Because this is a private header, changing it requires synchronized edits across all XPCS objects in the composite module.

## Test/Build Signals
Build coverage must include the full `pcs_xpcs` composite object. Runtime signals are successful register access through the helpers and correct interface/EEE/vendor behavior in the core and vendor files.
