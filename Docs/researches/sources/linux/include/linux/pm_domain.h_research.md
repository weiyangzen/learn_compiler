# Research: sources/linux/include/linux/pm_domain.h

## Purpose
Defines the generic device power-domain interface, including genpd provider state, consumer attachment helpers, OF provider hooks, and performance-state coordination.

## Important APIs/data structures
Key data types are `struct generic_pm_domain`, `struct generic_pm_domain_data`, `struct genpd_power_state`, `struct gpd_link`, `struct dev_power_governor`, and `struct dev_pm_domain_list`. Public helpers cover `pm_genpd_init()`, device/subdomain add/remove, `dev_pm_genpd_set_performance_state()`, notifier registration, hardware mode, always-on runtime PM, OF provider registration, and `dev_pm_domain_attach*()` wrappers. `PD_FLAG_*` and `GENPD_FLAG_*` bits define attachment and provider behavior.

## Control flow
Providers initialize a populated `generic_pm_domain`, optionally expose it through OF, and attach devices or subdomains. Consumers attach by index/name/list, start the domain, set performance state, and detach when done. Inline fallbacks short-circuit this flow when PM, genpd, sleep, or OF support is disabled.

## Dependencies
The header depends on device core, PM core, ktime, mutex/spinlock, notifier, OF, cpumask, and time64 types.

## Integration points
It bridges device links, runtime/system PM, OPP required devices, OF phandles, CPU idle governors, and power notifier chains.

## Risks
Callers must distinguish `ERR_PTR()`, `NULL`, zero-success stubs, and negative errors under different Kconfig paths. Provider flags must be set before `pm_genpd_init()`, and IRQ-safe domains require compatible parents.

## Test/build signals
Build coverage should include `CONFIG_PM_GENERIC_DOMAINS`, `CONFIG_PM_GENERIC_DOMAINS_OF`, `CONFIG_PM_GENERIC_DOMAINS_SLEEP`, `CONFIG_PM`, and disabled variants to catch stub semantics.
