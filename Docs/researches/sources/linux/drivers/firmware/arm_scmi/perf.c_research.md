# Research: sources/linux/drivers/firmware/arm_scmi/perf.c

## Purpose

`perf.c` implements the SCMI Performance protocol. It discovers performance domains and operating points, exposes performance limit/level and DVFS operations to SCMI clients, supports protocol v4 level-indexing mode, initializes fast channels where firmware advertises them, and registers performance limit/level change notifications.

## Important APIs/Data Structures

- `struct scmi_perf_info` stores global protocol state: domain count, power scale, statistics area, notification command availability, and per-domain array.
- `struct perf_dom_info` stores each domain's capabilities, rate limits, sustained frequency/performance, multiplier, public `scmi_perf_domain_info`, OPP array, fast-channel info, and lookup tables by level, index, and indicative frequency.
- `struct scmi_opp` represents one performance point: performance level, power, transition latency, indicative frequency, level index, and hash node.
- `perf_proto_ops` exports operations for domain info, limits get/set, level get/set, DVFS OPP registration, frequency set/get, estimated power, fast-switch capability/rate, and power scale.
- Event support is described by `perf_events`, `perf_event_ops`, and `perf_protocol_events` for `SCMI_EVENT_PERFORMANCE_LIMITS_CHANGED` and `SCMI_EVENT_PERFORMANCE_LEVEL_CHANGED`.
- The implementation uses common SCMI helpers for iterated responses, extended names, protocol message attributes, and fast-channel setup/doorbells.

## Control Flow

Protocol initialization allocates `scmi_perf_info`, queries protocol attributes to get the number of domains, power scale, stats address/size, and notification command availability, then allocates the per-domain array. For each domain it queries domain attributes, derives capability flags and frequency multiplier, initializes OPP lookup tables, fetches OPPs with the common iterator over `PERF_DESCRIBE_LEVELS`, sorts OPPs by performance, and initializes fast channels if supported. An action is registered to destroy xarrays on teardown, and the private state is attached to the protocol handle.

Limit and level operations first validate the domain, check capability flags, translate public performance levels to firmware level indexes when v4 level-indexing mode is active, then choose fast-channel MMIO if available or normal SCMI messages otherwise. Get operations perform the reverse translation from indexes to public levels. DVFS helpers translate between frequencies and performance levels using `mult_factor`, xarrays, and the frequency hash table.

Notification registration support checks per-domain capability flags, maps event ids to SCMI notification command ids, enables/disables firmware notifications through `PERF_NOTIFY_LIMITS` or `PERF_NOTIFY_LEVEL`, and converts raw payloads into public limit or level reports. Where possible, reports include translated frequencies in addition to raw performance levels.

## Dependencies

This file depends on kernel xarray, hashtable, sorting, I/O accessors, OPP APIs, device tree/platform headers, module support, SCMI tracepoints, `protocols.h`, and `notify.h`. It depends on core protocol handle callbacks supplied by `driver.c` and on public report/ops definitions in `linux/scmi_protocol.h`.

## Integration Points

- Registered by `driver.c` via `scmi_perf_register()` during SCMI core init.
- Consumed by SCMI cpufreq/devfreq/OPP users through `struct scmi_perf_proto_ops`.
- Uses SCMI notification core to deliver performance limits and level change reports.
- Uses core fast-channel helpers to map firmware-provided MMIO regions for high-frequency get/set paths.
- Uses Linux OPP core through `dev_pm_opp_add_dynamic()` and cleanup by `dev_pm_opp_remove_all_dynamic()` on failure.

## Risks

- Firmware can report duplicate or inconsistent OPP data. Duplicate xarray inserts are logged and skipped only for `-EBUSY`; other insert failures abort iteration.
- `MAX_OPPS` caps OPP collection at 64. Firmware reporting more resources through the iterator triggers common iterator validation errors.
- Frequency translation relies on `mult_factor`; rounded or zero sustained frequency/performance data can produce imprecise DVFS mappings.
- Level-indexing mode requires complete by-level and by-index mappings. Missing mappings return `-EIO` in get/set paths.
- Fast-channel MMIO bypasses normal SCMI message validation after initialization, so stale or incorrect firmware descriptions can affect live level/limit control.
- `scmi_dvfs_transition_latency_get()` indexes the last OPP and assumes at least one OPP was discovered.

## Test/Build Signals

- Build coverage requires SCMI Performance protocol registration and public SCMI protocol headers; OPP integration needs `linux/pm_opp.h`.
- Runtime signals include domain discovery logs, warnings about rounded multipliers or bad sustained values, failed OPP registration warnings, tracepoints for fast-channel calls, and notification enable debug failures.
- Important tests include v3 and v4 firmware, domains with and without set limits/perf levels, level-indexing mappings, fast-channel and message fallback paths, OPP registration failure cleanup, notification payload conversion, and polling level set/get users.
