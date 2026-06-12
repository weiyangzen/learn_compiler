# Research: sources/linux/drivers/media/platform/st/sti/Kconfig

## Purpose
`drivers/media/platform/st/sti/Kconfig` groups media drivers for STi platforms and includes the Kconfig files for the BDISP blitter, Delta decoder, and HVA encoder drivers.

## Important APIs/Data Structures
- Sources `drivers/media/platform/st/sti/bdisp/Kconfig`.
- Sources `drivers/media/platform/st/sti/delta/Kconfig`.
- Sources `drivers/media/platform/st/sti/hva/Kconfig`.

## Control Flow
Kconfig recursively loads the three STi driver Kconfig files. This file introduces no config symbols of its own.

## Dependencies
The file depends on the referenced STi subdriver Kconfig files existing. Individual driver dependencies are delegated to those files.

## Integration Points
It is included by the top-level ST media Kconfig. The BDISP Kconfig sourced here defines `VIDEO_STI_BDISP`, which maps to the BDISP Makefile and source files in this work item.

## Risks
Because this file is only a source aggregator, missing or mistyped source paths would silently remove a driver family from configuration. Dependency consistency must be maintained in each child Kconfig.

## Test/Build Signals
Configuration validation should confirm that BDISP, Delta, and HVA options appear under the ST media platform section. Build validation follows by enabling each option.
