# Research: sources/linux/include/linux/bcma/bcma_soc.h

## Purpose
This header declares the BCMA SoC host-bus registration entry point used by platform code to bring up BCMA cores on memory-mapped Broadcom SoCs.

## Important APIs/Data Structures
The key API is `__init bcma_host_soc_register(struct bcma_bus *bus)`. It takes a prepared BCMA bus structure and registers/enumerates it for SoC-hosted operation.

## Control Flow
Early platform code initializes a `bcma_bus` with SoC host information, then calls the registration function during init. The actual enumeration and device publication happen in the implementation.

## Dependencies
It depends on `struct bcma_bus` from the main BCMA header and init-section annotations.

## Integration Points
Broadcom SoC platform bring-up, BCMA core enumeration, and SoC-specific device registration connect here.

## Risks
Risks include calling the init-only registration function too late, incomplete bus initialization before registration, and using this path for non-SoC host types.

## Test/Build Signals
Build signals are SoC-host BCMA configuration coverage. Runtime signals include successful platform boot, BCMA core list population, and child device probes.
