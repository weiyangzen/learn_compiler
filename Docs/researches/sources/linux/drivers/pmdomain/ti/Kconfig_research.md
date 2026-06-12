# Research: sources/linux/drivers/pmdomain/ti/Kconfig

## Purpose
This Kconfig file defines TI power-domain provider options for OMAP PRM instances and TI SCI firmware-controlled devices.

## Important APIs/data structures
- `OMAP2PLUS_PRM` is a bool depending on and defaulting to `ARCH_OMAP2PLUS`.
- `TI_SCI_PM_DOMAINS` is a tristate under `SOC_TI`, depends on `TI_SCI_PROTOCOL`, and selects `PM_GENERIC_DOMAINS` when `PM` is enabled.

## Control flow
Configuration enables OMAP PRM support automatically for OMAP2+ builds and exposes the TI SCI PM domain driver for TI SoCs using System Control Interface firmware.

## Dependencies
OMAP PRM depends on OMAP architecture support. TI SCI PM domains require the TI SCI protocol driver and generic PM domains for runtime integration.

## Integration points
The symbols feed `drivers/pmdomain/ti/Makefile`, selecting `omap_prm.o` and `ti_sci_pm_domains.o`.

## Risks
The TI SCI help text notes the module may be needed early before rootfs is available; modular builds can therefore create boot-order problems for root devices. Missing `PM_GENERIC_DOMAINS` selection would break genpd provider registration.

## Test/build signals
OMAP2+ builds should set `CONFIG_OMAP2PLUS_PRM=y`. TI SCI builds should compile `ti_sci_pm_domains.o` and include generic PM domain support.
