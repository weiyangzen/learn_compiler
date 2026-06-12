# Research: sources/linux/drivers/gpu/drm/panel/panel-samsung-s6e63m0.h

## Purpose
This header defines the shared interface and command constants for the Samsung S6E63M0 panel core and its DSI/SPI transport wrappers.

## Important APIs/Data Structures
The file contains manufacturer command set definitions such as ELVSS, gamma delta, MIE, BCMODE, error check, ID reads, level-2 key, MTP key, display/source/interface/panel control, and positive gamma control. It declares `s6e63m0_probe()` with generic transport callback parameters and `s6e63m0_remove()`.

## Control Flow
The header does not execute control flow directly. Its command constants are used by the common core and transport wrappers to initialize the panel, read IDs, update gamma/ELVSS/ACL, and chunk DSI writes. The exported probe function lets a bus-specific driver pass transport data and read/write functions to the core.

## Dependencies
It relies on Linux kernel types available to including C files, especially `struct device`, `u8`, `size_t`, and `bool`. It is included by the shared core and both transport wrappers.

## Integration Points
`panel-samsung-s6e63m0-dsi.c` and `panel-samsung-s6e63m0-spi.c` include this header to call the common probe/remove functions. `panel-samsung-s6e63m0.c` includes it to use the command constants and export the declared API.

## Risks
Because command names are shared across transports, an incorrect constant can break both DSI and SPI variants. The transport callback API is minimal and assumes one-byte reads and full command-buffer writes; future extensions would need header and core changes.

## Test/Build Signals
Build signals are compile-time: all three S6E63M0 source files must agree on this header's prototypes and constants. Runtime validation is indirect through successful ID reads, initialization command sequences, and brightness updates in both DSI and SPI builds.
