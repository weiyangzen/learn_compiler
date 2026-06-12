# Research: sources/linux/drivers/ata/pata_parport/Kconfig
## Purpose
This Kconfig file defines the build-time feature matrix for the parallel-port ATA subsystem. It lets the core `PATA_PARPORT` driver be built separately from each protocol backend that knows how to talk to a specific adapter ASIC.

## Important APIs/Data Structures
The important structures here are Kconfig symbols rather than C data: `PATA_PARPORT_*` options for ATEN, BACKPACK, Shuttle, Freecom, KingByte, OnSpec, and other protocol modules, plus the `PATA_PARPORT_EPATC8` boolean for newer Shuttle EP1284 chips. Each symbol controls whether the corresponding object is built and whether module autoload is possible.

## Control Flow
Selection begins with the core `PATA_PARPORT` symbol, after which individual protocol modules can be enabled as tristates. `PATA_PARPORT_EPATC8` is only visible when `PATA_PARPORT_EPAT` is enabled and acts as a refinement of the EPAT backend rather than an independent module.

## Dependencies
The file depends entirely on the kernel Kconfig language and on the core `PATA_PARPORT` symbol being defined elsewhere. Its symbols are consumed directly by the matching Makefile and indirectly by each protocol source file's module registration path.

## Integration Points
Every backend listed in this file has a matching `.c` implementation in `drivers/ata/pata_parport/` and a matching `obj-$(CONFIG_...)` line in the local Makefile. The help text also documents which commercial adapter families each symbol is intended to cover, which is important because the core auto-probe logic can only test protocols that were actually built.

## Risks
If the wrong protocol modules are omitted at build time, the runtime auto-prober has no way to discover those adapters even if the core bus driver is loaded. The configuration is also highly fragmented, so maintenance errors can leave help text, Makefile entries, and actual backend support out of sync.

## Test/Build Signals
The build signal is direct: each symbol toggles whether a backend object appears in the `pata_parport` build. User-visible help text is also a signal here because it encodes the intended hardware matching assumptions for each module.
