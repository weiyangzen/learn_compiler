# Research: sources/linux/drivers/pmdomain/samsung/exynos-pm-domains.c

## Purpose
This driver provides generic PM-domain support for Samsung Exynos local power domains. It maps each domain node, writes the local power configuration register, and waits for status changes.

## Important APIs/Data Structures
`struct exynos_pm_domain_config` stores the SoC-specific local power configuration mask. `struct exynos_pm_domain` wraps `generic_pm_domain`, the MMIO base, and the mask. The key runtime routine is `exynos_pd_power()`, used by `exynos_pd_power_on()` and `exynos_pd_power_off()`.

## Control Flow
Probe selects the config from `samsung,exynos4210-pd` or `samsung,exynos5433-pd`, names the domain from `label` or the node name, maps the domain register, assigns genpd callbacks, optionally powers off Exynos4210 ARM domains during boot, initializes genpd based on status, registers a simple provider, and optionally links itself as a subdomain of a parent `power-domains` phandle.

## Dependencies
The driver depends on OF address mapping, generic PM domains, runtime PM, delay helpers, and Samsung-compatible device-tree nodes with a register region and optional `label` and parent `power-domains` properties.

## Integration Points
Each DT node is its own genpd provider. Parent/child power-domain relationships are declared by a `power-domains` phandle on the child node. Runtime PM consumers attach through standard genpd mechanisms.

## Risks
The register layout is assumed to use control at offset 0 and status at offset 4. Timeout handling is fixed to roughly 1 ms, so slow or misclocked hardware reports `-ETIMEDOUT`. Parent subdomain addition failures are warnings only, which can leave hierarchy incomplete.

## Test/Build Signals
Build with `CONFIG_EXYNOS_PM_DOMAINS`. Runtime signals include successful MMIO mapping, provider registration, no `Power domain <name> enable/disable failed` messages, and correct subdomain logs for nodes with parent domains.
