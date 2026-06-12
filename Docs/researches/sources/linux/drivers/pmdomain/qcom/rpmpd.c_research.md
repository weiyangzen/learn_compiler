# Research: sources/linux/drivers/pmdomain/qcom/rpmpd.c

## Purpose
This driver exposes legacy Qualcomm SMD RPM regulator resources as generic PM domains. It supports corner, level, floor-corner, and floor-level votes for CX, MX, GFX, SSC, LPI, and related domains across older Qualcomm SoCs.

## Important APIs/Data Structures
`struct rpmpd` wraps a `generic_pm_domain` with SMD RPM resource type, resource ID, vote key, peer, parent, current corner, max state, enable state, and sync-state flag. `struct rpmpd_req` is the packed RPM key/value request. Per-SoC `struct rpmpd_desc` arrays map dt-binding indices to reusable domain descriptors.

## Control Flow
`rpmpd_probe()` retrieves the parent `qcom_smd_rpm` handle, selects the SoC descriptor, initializes each genpd, assigns callbacks, marks active wakeup, builds optional subdomain links, and publishes a onecell provider. Power-on sends `KEY_ENABLE` and then applies the corner vote if one exists. Power-off sends disable and clears enabled state. Performance-state requests clamp to `max_state`, update the stored corner, and vote immediately if enabled or if the domain is a floor vote. Before sync-state, aggregation votes the maximum state to preserve early firmware state; `rpmpd_sync_state()` later sets real votes and clears disabled domains to corner 0.

## Dependencies
The driver depends on the Qualcomm SMD RPM core, generic PM domains, PM OPP performance states, and Qualcomm power dt-binding IDs. SMD write state constants (`QCOM_SMD_RPM_ACTIVE_STATE`, `QCOM_SMD_RPM_SLEEP_STATE`) define where active and sleep votes are sent.

## Integration Points
Device-tree compatible strings select per-SoC descriptors such as `qcom,msm8998-rpmpd` or `qcom,sm6125-rpmpd`. Consumers use indexed `power-domains` entries from the matching dt-binding header. Peer domains pair active-only and normal votes so active and sleep states are aggregated from both sides.

## Risks
The key comparison in `rpmpd_set_performance()` must match the encoded key values or floor votes may be suppressed while disabled. Shared static descriptors carry runtime state, so only one matching instance is expected. Wrong max-state selection can request unsupported RPM levels, while missing parent links can violate hardware power sequencing.

## Test/Build Signals
Build requires SMD RPM and PM domain support. Runtime validation includes a non-null parent RPM handle, provider registration, no empty-entry warnings for expected indices, successful SMD writes during power and OPP transitions, and stable behavior through `sync_state` without dropping required boot votes.
