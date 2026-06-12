# Research: sources/linux/drivers/pmdomain/ti/Makefile

## Purpose
This Makefile maps TI pmdomain Kconfig symbols to the OMAP PRM and TI SCI provider objects.

## Important APIs/data structures
The object rules are `obj-$(CONFIG_OMAP2PLUS_PRM) += omap_prm.o` and `obj-$(CONFIG_TI_SCI_PM_DOMAINS) += ti_sci_pm_domains.o`.

## Control flow
The build includes the OMAP PRM provider for OMAP2+ configurations and the TI SCI provider when its tristate is enabled.

## Dependencies
Kconfig provides the architecture and firmware dependencies; this file only consumes those symbols.

## Integration points
The selected objects register platform drivers or built-in drivers that publish genpd providers and, for OMAP PRM, reset controllers.

## Risks
Incorrect symbol/object mappings remove major TI power-management support from affected SoC builds.

## Test/build signals
A build with `CONFIG_OMAP2PLUS_PRM=y` should compile `omap_prm.o`; a build with `CONFIG_TI_SCI_PM_DOMAINS=y/m` should compile `ti_sci_pm_domains.o`.
