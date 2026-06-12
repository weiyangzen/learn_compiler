# Research: sources/linux/drivers/soc/bcm/brcmstb/Makefile

## Purpose
Builds Broadcom STB common SoC support objects and optional PM support.

## Important APIs/data structures
Unconditionally adds `common.o` and `biuctrl.o` within the BRCMSTB directory, and conditionally adds `pm/` for `CONFIG_BRCMSTB_PM`.

## Control flow
When kbuild enters the directory through `SOC_BRCMSTB`, common and BIU control objects are always built. If PM support is enabled, kbuild also descends into the `pm` subdirectory.

## Dependencies
Depends on the parent Makefile selecting this directory and on `BRCMSTB_PM` for suspend/resume code.

## Integration points
Provides BRCMSTB common support for the Broadcom SoC subsystem and optional suspend/resume integration.

## Risks
Because `common.o` and `biuctrl.o` are unconditional once in the directory, any build break in those files affects all `SOC_BRCMSTB` configurations.

## Test/build signals
Build with `CONFIG_SOC_BRCMSTB=y` validates common objects; enabling `CONFIG_BRCMSTB_PM=y` validates PM directory traversal.
