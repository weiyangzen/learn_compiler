# Research: sources/linux/drivers/soc/bcm/Makefile

## Purpose
Routes Broadcom SoC builds into the BRCMSTB subdirectory when Broadcom STB support is enabled.

## Important APIs/data structures
Uses `obj-$(CONFIG_SOC_BRCMSTB) += brcmstb/`.

## Control flow
kbuild descends into `drivers/soc/bcm/brcmstb/` only when `CONFIG_SOC_BRCMSTB` is enabled.

## Dependencies
Depends on `SOC_BRCMSTB` from the local Kconfig and the `brcmstb/Makefile`.

## Integration points
Connects the top-level Broadcom SoC option to BRCMSTB common, BIU control, and optional PM objects.

## Risks
If the symbol or directory name drifts, BRCMSTB drivers will not build despite Kconfig selection.

## Test/build signals
Broadcom STB builds with `CONFIG_SOC_BRCMSTB=y` should show kbuild entering `brcmstb/`.
