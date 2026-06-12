# Research: sources/linux/drivers/soc/bcm/Kconfig

## Purpose
Defines the Broadcom SoC driver menu and the top-level option for Broadcom STB SoC support.

## Important APIs/data structures
The main symbol is `SOC_BRCMSTB`, a bool depending on `ARCH_BRCMSTB || BMIPS_GENERIC || COMPILE_TEST` and selecting `SOC_BUS`. It sources `drivers/soc/bcm/brcmstb/Kconfig`.

## Control flow
Kconfig exposes the Broadcom menu, evaluates the STB support option, and then loads the BRCMSTB submenu file.

## Dependencies
Depends on Broadcom STB/BMIPS architecture symbols or compile testing, and the generic SoC bus when enabled.

## Integration points
Pairs with `drivers/soc/bcm/Makefile`, which descends into `brcmstb/` when `SOC_BRCMSTB` is enabled.

## Risks
Disabling or misconfiguring `SOC_BRCMSTB` hides all nested BRCMSTB options, including PM support. Since it selects `SOC_BUS`, dependency changes can affect identity registration support.

## Test/build signals
Kconfig parse, Broadcom defconfigs, and compile-test configurations validate this file.
