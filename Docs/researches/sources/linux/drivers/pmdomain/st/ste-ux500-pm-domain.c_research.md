# Research: sources/linux/drivers/pmdomain/st/ste-ux500-pm-domain.c

## Purpose
This driver registers the ST-Ericsson ux500 VAPE power domain as a generic PM-domain provider. The actual regulator gating is left as a placeholder for platform-specific implementation.

## Important APIs/Data Structures
The key object is `ux500_pm_domain_vape`, a `generic_pm_domain` named `VAPE` with no-op power callbacks. `ux500_pm_domains` is a onecell array indexed by `DOMAIN_VAPE` from `dt-bindings/arm/ux500_pm_domains.h`.

## Control Flow
At `arch_initcall`, the platform driver registers. Probe checks for an OF node, allocates onecell provider data, initializes each static genpd, and publishes the provider with `of_genpd_add_provider_onecell()`.

## Dependencies
The driver depends on generic PM domains, the ux500 dt-binding domain indices, and a device-tree node compatible with `stericsson,ux500-pm-domains`.

## Integration Points
Consumers reference the onecell provider by index. The comments document that device drivers must save and restore context in runtime PM callbacks if real regulator gating is later implemented.

## Risks
Power callbacks currently return success without changing hardware state, so consumers may believe a domain was gated when it was not. Extending this driver must preserve device context requirements and avoid turning off shared VAPE resources while active users remain.

## Test/Build Signals
Build with `CONFIG_UX500_PM_DOMAIN`. Runtime validation is mostly provider registration and successful consumer attachment; real power savings require additional hardware-specific gating implementation.
