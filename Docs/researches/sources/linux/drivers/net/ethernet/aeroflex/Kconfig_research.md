# Research: sources/linux/drivers/net/ethernet/aeroflex/Kconfig

## Purpose
This file defines configuration for the Aeroflex Gaisler GRETH Ethernet MAC driver.

## Important APIs/Data Structures
- `GRETH` is a tristate option labeled "Aeroflex Gaisler GRETH Ethernet MAC support".
- `GRETH` depends on `SPARC`.
- `GRETH` selects `PHYLIB` and `CRC32`.

## Control Flow
The top-level Ethernet Kconfig sources this file. If the build is for SPARC, users can enable `GRETH`, which directly controls inclusion of the Aeroflex directory in the parent Makefile and builds `greth.o` in the local Makefile.

## Dependencies
The driver is SPARC-scoped in Kconfig and depends on PHYLIB and CRC32. The C implementation also uses platform/OF resources, DMA, NAPI, MDIO, and netdevice APIs.

## Integration Points
`CONFIG_GRETH` is consumed both by `drivers/net/ethernet/Makefile` to enter `aeroflex/` and by `aeroflex/Makefile` to build `greth.o`.

## Risks
Unlike many vendor subtrees, there is no separate `NET_VENDOR_AEROFLEX` gate; the driver symbol gates both directory descent and object build. The strict SPARC dependency means compile-test coverage is not exposed here.

## Test/Build Signals
Expected signals are a visible GRETH prompt on SPARC Ethernet builds and `greth.o` compiled when `CONFIG_GRETH` is enabled.
