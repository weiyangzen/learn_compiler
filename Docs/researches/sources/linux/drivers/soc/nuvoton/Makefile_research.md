# Research: sources/linux/drivers/soc/nuvoton/Makefile

## Purpose
This Makefile wires the Nuvoton WPCM450 SoC identification driver into Kbuild.

## Important APIs/Data Structures
The only build rule is `obj-$(CONFIG_WPCM450_SOC) += wpcm450-soc.o`.

## Control Flow
Kbuild includes `wpcm450-soc.o` as built-in or module according to `CONFIG_WPCM450_SOC`. No composite objects, custom flags, or generated sources are involved.

## Dependencies
Dependencies are inherited entirely from `WPCM450_SOC` in Kconfig and from the included headers in `wpcm450-soc.c`.

## Integration Points
This file is the build link between the Kconfig option and the SoC bus registration implementation.

## Risks
There are no complex build risks. The main risk is that adding further Nuvoton SoC drivers would require extending this directory-level Makefile without disturbing the existing symbol mapping.

## Test/Build Signals
A targeted build with `CONFIG_WPCM450_SOC=y` should compile `drivers/soc/nuvoton/wpcm450-soc.o`; with `m`, it should produce the corresponding module object.
