# Research: sources/linux/drivers/net/mdio/mdio-cavium.h

## Purpose
Defines the shared register layout, endian-aware bitfield unions, accessors, and function declarations for Cavium SMI/MDIO controller users.

## Important APIs/Data Structures
Key definitions include `enum cavium_mdiobus_mode`, register offsets `SMI_CMD`, `SMI_WR_DAT`, `SMI_RD_DAT`, `SMI_CLK`, `SMI_EN`, unions `cvmx_smix_*`, and `struct cavium_mdiobus`. It also declares the exported C22/C45 callbacks from `mdio-cavium.c`.

## Control Flow
This header has no runtime control flow. It selects CSR accessors for `CONFIG_CAVIUM_OCTEON_SOC` and generic 64-bit MMIO access otherwise.

## Dependencies
Depends on bitfield endianness macros, OCTEON CSR helpers on OCTEON builds, or `io-64-nonatomic-lo-hi` for generic builds.

## Integration Points
Included by `mdio-cavium.c`, `mdio-octeon.c`, and sibling Cavium-family MDIO wrappers. It is the ABI between wrapper probe code and shared transaction functions.

## Risks
Union bitfield layout must match hardware and endianness. Wrong accessors or register offsets would break every wrapper using the shared callbacks.

## Test/Build Signals
Build signals are successful compilation on OCTEON and non-OCTEON 64-bit targets. Runtime confidence comes from wrapper drivers enabling SMI and successfully using the declared C22/C45 operations.
