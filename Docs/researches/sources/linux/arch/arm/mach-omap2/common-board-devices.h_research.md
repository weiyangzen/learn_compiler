# Research: sources/linux/arch/arm/mach-omap2/common-board-devices.h

## Purpose
This tiny header exposes shared legacy board-device declarations for OMAP common board support, specifically for N8x0-era Menelaus integration.

## Important APIs/Data Structures
The surface consists of `n8x0_legacy_init()`, returning a board-specific opaque pointer, and the external `n8x0_menelaus_platform_data` object of type `struct menelaus_platform_data`.

## Control Flow
There is no implementation here. The header only declares legacy board helper entry points.

## Dependencies
It includes `<linux/mfd/menelaus.h>` for the Menelaus platform-data definition.

## Integration Points
Legacy board files can include this header to access shared N8x0 helper data without depending on local definitions. The file sits at the boundary between `mach-omap2` common code and old board-specific initialization.

## Risks
The header is small and low-risk, but it clearly serves legacy, non-DT board support. That makes it sensitive to refactors that remove old board code or change Menelaus interfaces.

## Test/Build Signals
The only direct signal is successful compilation of legacy board files that include it. There are no tests or runtime behaviors in the header itself.
