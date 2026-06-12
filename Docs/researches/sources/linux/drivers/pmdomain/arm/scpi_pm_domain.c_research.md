# Research: sources/linux/drivers/pmdomain/arm/scpi_pm_domain.c

## Purpose
`scpi_pm_domain.c` exposes ARM SCPI firmware device power states as generic PM domains.

## Important APIs/Data Structures
`struct scpi_pm_domain` wraps `generic_pm_domain`, SCPI ops, and a domain ID. `enum scpi_power_domain_state` defines driver-local ON and OFF values because the SCPI state encoding is not well standardized.

## Control Flow
Probe gets SCPI ops, validates device power-state callbacks, reads `num-domains` from device tree, allocates domains and onecell data, names each domain from the OF node plus index, initializes all domains as off for Linux reference-counting purposes, and registers an OF onecell provider. Power on/off calls `device_set_power_state()` and then verifies the state with `device_get_power_state()`.

## Dependencies
The driver depends on the SCPI protocol framework, OF properties, platform device binding, generic PM-domain APIs, and managed allocation helpers.

## Integration Points
Device-tree compatible `arm,scpi-power-domains` binds this provider. Consumers use standard OF `power-domains` references to select a firmware domain index.

## Risks
The ON/OFF state values may differ between firmware implementations, as noted in the source. The probe path ignores the return value from `of_genpd_add_provider_onecell()`, so provider registration failure is not propagated. Domains are treated as off even if firmware left them on, which preserves Linux reference counting but can diverge from hardware state until a consumer powers on.

## Test/Build Signals
Build with `CONFIG_ARM_SCPI_POWER_DOMAIN`. Runtime validation should check `num-domains` parsing, provider registration, set/get verification after on/off, probe deferral until SCPI ops are available, and behavior on firmware that uses different state encodings.
