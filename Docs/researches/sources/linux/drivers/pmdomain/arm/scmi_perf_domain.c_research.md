# Research: sources/linux/drivers/pmdomain/arm/scmi_perf_domain.c

## Purpose
`scmi_perf_domain.c` exposes SCMI performance domains as generic PM domains with performance-state support and firmware-provided OPP tables.

## Important APIs/Data Structures
`struct scmi_perf_domain` wraps `generic_pm_domain` with SCMI performance protocol ops, protocol handle, domain info, and domain ID. Important callbacks are `scmi_pd_set_perf_state()`, `scmi_pd_attach_dev()`, and `scmi_pd_detach_dev()`.

## Control Flow
Probe requires a `#power-domain-cells` provider node, obtains SCMI performance ops, reads the number of domains, allocates genpd and onecell data, and initializes each domain as always-on with firmware OPP-table and firmware device-name flags. Attach adds dynamic OPPs for devices when firmware allows setting performance. Detach removes dynamic OPPs. Set-performance rejects zero and calls `level_set()`. Remove deletes the OF provider and removes each genpd.

## Dependencies
The driver depends on the SCMI performance protocol, generic PM-domain APIs, OF provider registration, OPP framework dynamic tables, and SCMI device-driver registration.

## Integration Points
SCMI core binds the driver for `SCMI_PROTOCOL_PERF`. Consumer devices reference performance domains through OF power-domain cells and can use genpd performance states backed by SCMI performance levels.

## Risks
The driver only creates a provider if the SCMI node declares `#power-domain-cells`; missing DT property silently disables it. Domains without `set_perf` attach but skip OPP creation. Zero performance state is rejected, so consumers must use valid SCMI levels. Error unwind must remove only initialized genpds.

## Test/Build Signals
Build with `CONFIG_ARM_SCMI_PERF_DOMAIN` and OPP support. Runtime validation should check provider creation, firmware OPP population, set-performance calls, detach cleanup with `dev_pm_opp_remove_all_dynamic()`, no-provider behavior when DT lacks cells, and removal of all registered genpds.
