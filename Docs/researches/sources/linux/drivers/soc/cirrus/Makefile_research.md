# Research: sources/linux/drivers/soc/cirrus/Makefile

## Purpose
Builds the Cirrus EP93xx SoC support object.

## Important APIs/Data Structures
The unconditional `obj-y += soc-ep93xx.o` is guarded by directory/Kconfig inclusion for the architecture.

## Control Flow
Kbuild links `soc-ep93xx.o` into the kernel image for this directory.

## Dependencies
Relies on `drivers/soc/cirrus/Kconfig` to constrain when the directory is active.

## Integration Points
Connects the EP93xx syscon/auxiliary registration implementation to the kernel build.

## Risks
No runtime logic here. Build risk is limited to Kconfig/Makefile mismatch.

## Test/Build Signals
An EP93xx kernel build should include `drivers/soc/cirrus/soc-ep93xx.o`.
