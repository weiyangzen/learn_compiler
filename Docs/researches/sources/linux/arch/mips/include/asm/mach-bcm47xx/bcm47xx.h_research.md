# Research: sources/linux/arch/mips/include/asm/mach-bcm47xx/bcm47xx.h

## Purpose
This header is the top-level BCM47xx bus identity contract. It abstracts whether the platform is built around an SSB or BCMA interconnect and exposes one shared global bus object plus a helper to set the system type from a chip ID.

## Important APIs/Data Structures
The key types are `enum bcm47xx_bus_type` and `union bcm47xx_bus`. The main APIs are the exported globals `bcm47xx_bus`, `bcm47xx_bus_type`, and `bcm47xx_set_system_type(u16 chip_id)`.

## Control Flow
Early platform code determines which bus fabric is present, sets `bcm47xx_bus_type`, populates the appropriate union member, and then uses `bcm47xx_set_system_type()` to expose a human-readable machine type to the rest of the kernel. Later subsystem code branches on the selected fabric.

## Dependencies
This header directly includes SSB, BCMA, BCMA SoC, NVRAM, and SPROM headers from the broader kernel. The enum entries and union fields are also configuration-gated, so valid builds depend on `CONFIG_BCM47XX_SSB` and/or `CONFIG_BCM47XX_BCMA`.

## Integration Points
It integrates board discovery, NVRAM/SPROM parsing, and bus-specific driver bring-up behind one machine-level contract. It is also the hinge point for code that must work on either the legacy SSB path or the newer BCMA path.

## Risks
The type system here is intentionally loose: a global union plus a separate discriminator requires consumers to respect `bcm47xx_bus_type`. Misuse would compile cleanly but interpret the wrong bus object. Configurations that accidentally omit both bus types would also undermine the contract.

## Test/Build Signals
Build signals include successful configuration with the intended bus backend and correct resolution of the included bus headers. Runtime signals are correct bus detection, proper system type naming, and successful downstream enumeration of on-chip devices.
