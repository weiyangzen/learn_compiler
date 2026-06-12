# Research: sources/linux/drivers/pmdomain/qcom/rpmhpd.c

## Purpose
This driver exposes Qualcomm RPMh ARC resources as generic PM domains with performance-state support. It translates genpd on/off and level requests into RPMh active, wake, and sleep votes for many RPMh-based SoCs.

## Important APIs/Data Structures
`struct rpmhpd` wraps one `generic_pm_domain` and stores the RPMh resource name, command DB address, current corner, active-only peer, optional parent, level mapping, enable corner, and sync-state flag. `struct rpmhpd_desc` groups per-SoC arrays indexed by dt-binding IDs. Important callbacks are `rpmhpd_power_on()`, `rpmhpd_power_off()`, `rpmhpd_set_performance_state()`, `rpmhpd_probe()`, and `rpmhpd_sync_state()`.

## Control Flow
Probe selects a descriptor from the OF match table, allocates onecell genpd data, resolves each resource name through command DB, validates the ARC slave ID, reads level-to-corner mappings, initializes genpd callbacks, and adds declared parent/child relationships. Power-on votes at least the first non-zero enable corner; power-off votes zero. Performance-state requests are mapped to the first command DB level that satisfies the requested level and are sent immediately only if the domain is enabled. Before `sync_state`, votes are clamped high to avoid dropping bootloader or early consumer requirements; `sync_state` then marks domains synced and reapplies actual aggregated votes.

## Dependencies
The driver depends on RPMh transport (`rpmh_write()` and `rpmh_write_async()`), Qualcomm command DB (`cmd_db_read_addr()`, aux data, slave IDs), generic PM domains, OPP performance-state consumers, and dt-binding IDs from Qualcomm power headers. It is registered with `core_initcall()`.

## Integration Points
Device trees bind this provider through compatible strings such as `qcom,sdm845-rpmhpd` and consumers reference indexed power domains from the matching dt-binding header. Active-only domains share peer state with their normal counterparts so ACTIVE_ONLY, WAKE_ONLY, and SLEEP votes are aggregated consistently. Some domains also attach as genpd subdomains of MX or CX parents.

## Risks
Static `struct rpmhpd` instances are reused across descriptors, so shared mutable fields must be reinitialized correctly at probe. Incorrect command DB aux data, skipped retention levels, or missing peers can produce wrong voltage corners. Prematurely lowering votes before sync-state could destabilize devices left on by firmware.

## Test/Build Signals
Build requires Qualcomm RPMh, command DB, PM domains, and the dt-binding headers. Runtime signals include successful command DB lookup for every resource name, no ARC slave mismatch errors, correct provider registration, and consumers successfully changing OPP performance states without RPMh write failures.
