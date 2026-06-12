# Research: sources/linux/drivers/pmdomain/arm/Makefile

## Purpose
This Makefile builds ARM firmware-backed PM-domain provider objects.

## Important APIs/Data Structures
It maps `ARM_SCMI_PERF_DOMAIN` to `scmi_perf_domain.o`, `ARM_SCMI_POWER_DOMAIN` to `scmi_pm_domain.o`, and `ARM_SCPI_POWER_DOMAIN` to `scpi_pm_domain.o`.

## Control Flow
Kbuild includes each object as built-in or module according to its tristate symbol.

## Dependencies
The objects rely on the SCMI or SCPI protocol frameworks and generic PM-domain support selected by Kconfig.

## Integration Points
It is reached from the top-level PM-domain Makefile's `arm/` descent.

## Risks
Object-symbol mismatch would prevent configured providers from building; module naming affects documented load names.

## Test/Build Signals
Build each symbol enabled and disabled, including modular SCMI/SCPI provider builds.
