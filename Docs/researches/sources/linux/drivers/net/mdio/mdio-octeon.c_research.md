# Research: sources/linux/drivers/net/mdio/mdio-octeon.c

## Purpose
Provides the platform wrapper for Cavium OCTEON MDIO buses using the shared Cavium SMI callbacks.

## Important APIs/Data Structures
Uses `struct cavium_mdiobus` from `mdio-cavium.h`, SMI enable union `cvmx_smix_en`, and the shared C22/C45 callback functions exported by `mdio-cavium.c`.

## Control Flow
Probe allocates a managed bus plus Cavium private state, maps the SMI register resource, enables the SMI block, assigns bus name/id/parent and C22/C45 callbacks, then registers OF PHY children. On registration failure or remove, it disables SMI; remove also unregisters the bus.

## Dependencies
Depends on OF address/MDIO helpers, platform devices, Cavium shared MDIO code, and 64-bit SMI register accessors.

## Integration Points
Matched by `cavium,octeon-3860-mdio`. It is the SoC-specific owner of register mapping and enable/disable while common transaction logic lives in `mdio-cavium.c`.

## Risks
The bus ID uses the mapped register-base pointer string, which is unique but hardware-address-like. Correct operation depends on SMI enable state and shared mode switching. Probe failure must disable SMI to avoid leaving hardware active.

## Test/Build Signals
Build under `CONFIG_MDIO_OCTEON`. Runtime signals include `Probed` log, OF PHY registration, successful C22/C45 reads, and SMI disable on remove or register failure.
