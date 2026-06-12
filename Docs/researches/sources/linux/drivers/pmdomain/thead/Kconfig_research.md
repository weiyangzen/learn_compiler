# Research: sources/linux/drivers/pmdomain/thead/Kconfig

## Purpose
This Kconfig file defines the build option for the T-HEAD TH1520 power-domain controller.

## Important APIs/data structures
`TH1520_PM_DOMAINS` is a tristate option named `Support TH1520 Power Domains`. It depends on `TH1520_AON_PROTOCOL` and selects `REGMAP_MMIO` and `AUXILIARY_BUS`.

## Control flow
There is no runtime control flow. When selected, the option allows the Makefile to build `th1520-pm-domains.o` either built-in or as a module.

## Dependencies
The AON firmware protocol dependency supplies the power-update channel used by the driver. The selected auxiliary bus support is required for the GPU power sequencer and reboot auxiliary devices created by the driver.

## Integration points
This file is included from the pmdomain Kconfig hierarchy. The symbol drives `drivers/pmdomain/thead/Makefile`.

## Risks
If `AUXILIARY_BUS` or the AON protocol dependency is missing, the driver would fail to link. Because the driver can be modular, boot ordering matters for consumers that expect TH1520 domains early.

## Test/build signals
Expected signals are `CONFIG_TH1520_PM_DOMAINS=y` or `m`, selected auxiliary bus support, and compilation of `th1520-pm-domains.o`.
