# Research: sources/linux/arch/x86/kernel/cpu/resctrl/intel_aet.c

## Purpose
This file integrates Intel Application Energy Telemetry (AET), exposed through Intel PMT telemetry regions, into resctrl as package-scoped monitoring events keyed by RMID.

## Important APIs/data structures
- `struct pmt_event`: maps a resctrl event ID to telemetry slot metadata.
- `struct event_group`: describes one PMT telemetry schema/GUID and its events.
- Static known groups:
  - `energy_0x26696143`
  - `perf_0x26557651`
- Public interfaces:
  - `intel_handle_aet_option()`
  - `intel_aet_get_events()`
  - `intel_aet_exit()`
  - `intel_aet_read_event()`
  - `intel_aet_mon_domain_setup()`

## Control flow
At setup time, boot options may force event groups on or off. `intel_aet_get_events()` queries PMT feature groups from the PMT driver for each known event group, filters telemetry regions by GUID/package/size, verifies RMID capacity, and enables each supported event in generic resctrl. Successful groups retain a reference to their PMT region group.

At runtime, `intel_aet_read_event()` derives the parent `event_group` from the passed `arch_priv` pointer, computes the MMIO slot for the `(rmid,event)` pair, iterates telemetry regions belonging to the requested package domain, sums valid counters, and returns `-EINVAL` if no aggregator has valid data.

Package monitor domain setup simply allocates a package-scoped monitor domain object and registers it with generic resctrl.

## Dependencies
- Intel PMT feature APIs and VSEC/telemetry region data structures.
- Generic resctrl monitor-event enablement and domain registration.
- Topology package-count helpers.
- RCU/list infrastructure for domain registration symmetry with the rest of resctrl.

## Integration points
- Optional backend for `RDT_RESOURCE_PERF_PKG`.
- `core.c` calls `intel_aet_get_events()` before mount and may build monitor domains late.
- `monitor.c` routes package resource reads into `intel_aet_read_event()`.

## Risks
- The code depends on PMT XML-defined MMIO schemas remaining aligned with the hard-coded GUID/event descriptions.
- RMID availability may differ across aggregators; forced enablement intentionally truncates usable RMIDs to the minimum observed.
- Invalid or partial telemetry regions are tolerated, so behavior can degrade silently to fewer events/domains.

## Test/build signals
- Built only with `CONFIG_X86_CPU_RESCTRL_INTEL_AET`.
- Runtime signals include resctrl log lines announcing detected PMT-backed monitoring groups and successful package-domain reads.
