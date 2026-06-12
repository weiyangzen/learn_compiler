# Research: sources/linux/drivers/soc/bcm/brcmstb/Kconfig

## Purpose
Defines BRCMSTB-specific SoC driver options nested under `SOC_BRCMSTB`, currently suspend/resume support.

## Important APIs/data structures
The symbol `BRCMSTB_PM` is a bool defaulting to `y` when visible and depending on `PM && BMIPS_GENERIC`.

## Control flow
The file is active only under `if SOC_BRCMSTB`. Kconfig exposes `BRCMSTB_PM` when its dependencies are met, then closes the conditional.

## Dependencies
Depends on the top-level Broadcom STB option, kernel PM support, and BMIPS generic platform support.

## Integration points
`BRCMSTB_PM` controls whether `drivers/soc/bcm/brcmstb/pm/` is built by the local Makefile. Common BRCMSTB support is not controlled here because it is always built within the subdirectory.

## Risks
PM support is hidden for non-BMIPS builds even when `SOC_BRCMSTB` is enabled for compile testing or other architectures. Default-y behavior means PM code is normally included on eligible builds.

## Test/build signals
Kconfig visibility and BMIPS PM builds validate this option. Compile with `CONFIG_BRCMSTB_PM=y` verifies the downstream pm directory.
