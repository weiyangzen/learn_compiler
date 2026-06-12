# Research: sources/linux/drivers/soc/dove/Makefile

## Purpose
Builds Marvell Dove PMU support.

## Important APIs/Data Structures
The only rule links `pmu.o` unconditionally for this directory.

## Control Flow
Kbuild includes the PMU driver when the Dove SoC directory participates in the build.

## Dependencies
Runtime feature dependencies are inside `pmu.c`; this file only names the object.

## Integration Points
Connects power-domain, reset-controller, and PMU IRQ support to the Dove SoC build.

## Risks
No direct runtime risk. Build risk is limited to object name drift.

## Test/Build Signals
Dove-enabled builds should produce `drivers/soc/dove/pmu.o`.
