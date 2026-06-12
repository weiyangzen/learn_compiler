# Research: sources/linux/drivers/pmdomain/tegra/powergate-bpmp.c

## Purpose
This file discovers Tegra powergate domains exposed by BPMP firmware and registers them as Linux generic PM domains. It translates genpd power requests into BPMP `MRQ_PG` messages.

## Important APIs/data structures
- `struct tegra_powergate_info` holds firmware-reported powergate IDs and names during discovery.
- `struct tegra_powergate` wraps a `generic_pm_domain`, the owning `tegra_bpmp`, and the firmware powergate ID.
- `tegra_bpmp_powergate_set_state()`, `get_state()`, `get_max_id()`, and `get_name()` issue BPMP `MRQ_PG` commands.
- `tegra_powergate_add()` creates and initializes one genpd; `tegra_bpmp_add_powergates()` creates the onecell array.
- `tegra_powergate_xlate()` maps an OF power-domain argument to the genpd whose firmware ID matches.
- `tegra_bpmp_init_powergates()` is the exported integration entry point for BPMP setup.

## Control flow
Initialization asks BPMP for the maximum powergate ID, walks every ID, and keeps only entries with a non-empty firmware name. It creates a genpd for each discovered powergate, setting callbacks that call `CMD_PG_SET_STATE` with `PG_STATE_ON` or `PG_STATE_OFF`. After the onecell data is populated, it installs the custom xlate function and registers the provider on the BPMP OF node. Error paths remove initialized genpds and free discovered names.

## Dependencies
The file depends on the Tegra BPMP core, BPMP ABI definitions, platform OF data, dynamic allocation helpers, and generic PM domains. It assumes BPMP firmware supports `CMD_PG_GET_MAX_ID`, `CMD_PG_GET_NAME`, `CMD_PG_GET_STATE`, and `CMD_PG_SET_STATE`.

## Integration points
`tegra_bpmp_init_powergates()` is called by the Tegra BPMP subsystem, not by a local platform driver in this file. OF consumers reference BPMP powergate IDs, and `tegra_powergate_xlate()` resolves sparse firmware IDs to the compact genpd array. The provider data is stored in `bpmp->genpd`.

## Risks
Firmware errors can be collapsed into `-EINVAL` or, for `get_state()` transfer failures, treated as powered off, which may misrepresent the actual state. Powergate names are duplicated twice during discovery/addition and must be freed on all failure paths. Sparse IDs and holes require the custom xlate path; replacing it with simple onecell indexing would break devicetree bindings.

## Test/build signals
Build requires `CONFIG_SOC_TEGRA_POWERGATE_BPMP`. Runtime signals include BPMP debug logs for maximum ID, holes, and added domains, successful provider registration, and consumers resolving firmware IDs. Failure logs from provider registration or genpd removal indicate initialization/unwind issues.
