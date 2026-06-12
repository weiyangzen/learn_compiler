# Research: sources/linux/include/linux/omap-gpmc.h

## Purpose
Declares interfaces for the TI OMAP General Purpose Memory Controller, including NAND/OneNAND integration, chip-select configuration, timing calculation, and DT setting reads.

## Important APIs/data structures
`struct gpmc_nand_ops` exposes NAND write-buffer-empty status; `struct gpmc_onenand_info` records sync read/write and burst length. APIs include NAND ops lookup, OneNAND timing setup, timing calculation, chip-select register/settings programming, request/free, controller configure, and DT settings read.

## Control flow
Memory-device drivers calculate timings from device and GPMC settings, request a chip-select window, program settings/timings/registers, use NAND/OneNAND helpers where relevant, and free the chip-select on teardown.

## Dependencies
Depends on `<linux/platform_data/gpmc-omap.h>`, device nodes, OMAP GPMC configuration, and `CONFIG_OMAP_GPMC` for some helpers.

## Integration points
Integrates OMAP external-memory devices such as NAND and OneNAND with the shared GPMC controller.

## Risks
Timing parameters directly affect bus transactions; wrong chip-select size/base or sync settings can make flash inaccessible or corrupt data. Disabled GPMC support returns NULL or `-EINVAL` for selected helpers.

## Test/build signals
Build signals include OMAP memory drivers compiling under enabled and disabled configs. Runtime signals include successful CS allocation, stable flash probing, and timing values accepted by the controller.
