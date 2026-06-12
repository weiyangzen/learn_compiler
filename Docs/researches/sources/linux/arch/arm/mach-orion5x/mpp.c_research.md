# Research: sources/linux/arch/arm/mach-orion5x/mpp.c

## Purpose
MPP configuration shim for Orion5x. It identifies the running SoC variant and forwards board-provided MPP tables to the shared Orion MPP configurator with the proper capability mask.

## Important APIs/Data Structures
Notable callable symbols: `orion5x_variant`, `orion5x_pcie_id`, `orion5x_mpp_conf`.

## Control Flow
`orion5x_mpp_conf()` is the only real entry point. It identifies the running chip through `orion5x_variant()` and forwards the board-supplied MPP array plus the SoC-availability mask to `orion_mpp_conf()`.

## Dependencies
Direct include dependencies: `linux/kernel.h`, `linux/init.h`, `linux/io.h`, `plat/mpp.h`, `orion5x.h`, `mpp.h`, `common.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
No special algorithmic risk stands out, but this machine-layer code still has high blast radius because it runs during boot and hardware bring-up.

## Test/Build Signals
## Test/build signals
heavily boot-path oriented (`__init`).
