# Research: sources/linux/drivers/soc/bcm/brcmstb/pm/Makefile

## Purpose
Defines which Broadcom STB power-management objects are built for BMIPS systems.

## Important APIs/Data Structures
The single object list attaches `s2-mips.o`, `s3-mips.o`, and `pm-mips.o` to `CONFIG_BMIPS_GENERIC`.

## Control Flow
Kbuild evaluates `obj-$(CONFIG_BMIPS_GENERIC)` and includes the MIPS suspend assembly and C platform PM implementation only when BMIPS generic support is enabled.

## Dependencies
Depends on the surrounding Linux Kbuild system and on `CONFIG_BMIPS_GENERIC`. The listed objects share declarations in `pm.h`.

## Integration Points
This Makefile is the build connection between the Broadcom STB PM directory and the architecture-specific BMIPS suspend implementation.

## Risks
If the config symbol is disabled, the suspend/resume code and assembly entry points are not linked. Adding files here without matching config guards could break non-MIPS builds.

## Test/Build Signals
A BMIPS generic kernel should link `brcm_pm_do_s2`, `brcm_pm_do_s3`, and `brcmstb_pm_init`. Non-BMIPS builds should not reference these objects.
