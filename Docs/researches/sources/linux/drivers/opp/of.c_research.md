# Research: sources/linux/drivers/opp/of.c

## Purpose
`of.c` implements Device Tree integration for the OPP framework. It discovers `operating-points-v2` or legacy `operating-points` bindings, parses OPP keys, voltages, power, interconnect bandwidth, supported hardware masks, suspend flags, required OPP links, CPU sharing, and Energy Model registration inputs.

## Important APIs and Data Structures
- Public OF table APIs: `dev_pm_opp_of_add_table()`, `devm_pm_opp_of_add_table()`, indexed variants, `dev_pm_opp_of_remove_table()`, `dev_pm_opp_of_cpumask_add_table()`, and `dev_pm_opp_of_cpumask_remove_table()`.
- Discovery helpers: `dev_pm_opp_of_get_opp_desc_node()`, `_managed_opp()`, `_of_init_opp_table()`, and `_of_clear_opp_table()`.
- Required OPP APIs: `of_get_required_opp_performance_state()`, `dev_pm_opp_of_has_required_opp()`, `dev_pm_opp_get_of_node()`, and lazy-link helpers.
- Interconnect and EM APIs: `dev_pm_opp_of_find_icc_paths()`, `dev_pm_opp_calc_power()`, and `dev_pm_opp_of_register_em()`.
- Static state: `lazy_opp_tables`, protected by `opp_table_lock`, tracks OPP tables waiting for required OPP tables to appear.
- Key structures are `struct opp_table`, `struct dev_pm_opp`, DT `struct device_node`, required table arrays, and interconnect path arrays.

## Control Flow
- `_of_init_opp_table()` reads backward-compatible latency and voltage tolerance from the device node, detects genpd nodes, finds the indexed `operating-points-v2` table, records `opp-shared`, and preallocates required OPP table slots based on the first OPP child.
- `_managed_opp()` lets multiple devices reuse one OPP table only when the DT table node is already registered and marked `opp-shared`.
- Required OPP setup first resolves target OPP tables by the parent node of each required OPP. Missing tables place the source table on `lazy_opp_tables`; `lazy_link_required_opp_table()` revisits those entries whenever a new table is added and links individual `opp->required_opps`.
- V2 table parsing in `_of_add_opp_table_v2()` increments `parsed_static_opps` if already parsed, otherwise iterates available OPP children and calls `_opp_add_static_v2()`. Each OPP reads rate/bandwidth/level keys, filters `opp-supported-hw`, parses supplies and required OPPs, sets suspend metadata, updates latency maxima, and notifies add events through the core.
- V1 parsing in `_of_add_opp_table_v1()` reads `<freq-kHz volt-uV>` pairs from `operating-points`, converts frequency to Hz, and delegates to `_opp_add_v1()`.
- `dev_pm_opp_of_find_icc_paths()` first checks whether OPPs define `opp-peak-kBps`, then resolves interconnect path pairs from the device node and stores them in `opp_table`.
- CPU helpers add/remove tables across masks and infer sharing CPUs by comparing `operating-points-v2` phandles.
- Energy Model registration prefers per-OPP `opp-microwatt` power values and otherwise computes power from `dynamic-power-coefficient`, voltage, and frequency.

## Dependencies
- Generic OPP core internals from `opp.h` and `core.c`.
- Device Tree, CPU, PM domain/genpd, interconnect, and Energy Model frameworks.
- Binding properties used include `operating-points-v2`, `operating-points`, `opp-hz`, `opp-level`, `opp-microvolt`, `opp-microamp`, `opp-microwatt`, `opp-peak-kBps`, `opp-avg-kBps`, `opp-supported-hw`, `required-opps`, `opp-suspend`, `opp-shared`, `clock-latency`, `clock-latency-ns`, `voltage-tolerance`, and `dynamic-power-coefficient`.

## Integration Points
- `core.c` calls `_of_init_opp_table()` during table allocation and `_of_clear_opp_table()`/`_of_clear_opp()` during teardown.
- Device drivers use exported OF APIs to populate OPP tables before calling generic OPP lookup or transition routines.
- CPUFreq and schedutil/Energy Model users depend on the CPU mask and EM registration helpers.
- PM domains use required OPP and performance-state translation to propagate constraints across genpd hierarchies.
- Interconnect bandwidth parsed here is consumed by `_set_opp_bw()` in `core.c`.

## Risks
- The required OPP resolver matches tables by DT node and may initially choose the wrong sibling when several devices instantiate separate OPP tables from one node; `dev_pm_opp_set_config()` later cross-checks required devices, but lazy states remain subtle.
- A missing required table delays usability; callers can receive `-EBUSY` while `lazy_linking_pending()` is true.
- Regulator count is inferred from the first parsed voltage/current/power property when not configured. Mixed or malformed OPP supply properties can poison the whole table.
- `opp-hz` is parsed as `u64` then cast to `unsigned long`; high frequencies warn on truncation.
- `_of_add_opp_table_v2()` must unwind static OPPs on parse errors while preserving shared `parsed_static_opps` accounting.
- Energy Model registration silently returns `-EINVAL` with only debug logs when required power properties are absent or inconsistent.

## Test and Build Signals
- Build with `CONFIG_PM_OPP` and `CONFIG_OF`; Energy Model paths need `CONFIG_ENERGY_MODEL`.
- DT validation should cover v1 and v2 tables, shared tables, indexed OPP tables, required OPPs, supported hardware filtering, voltage triplets, bandwidth arrays, and suspend OPP selection.
- Runtime signals include nonzero `dev_pm_opp_get_opp_count()`, successful cpumask add/remove unwind, expected interconnect path count, and successful `em_dev_register_perf_domain()` when power data is present.
- Error-path tests should cover empty OPP tables, mismatched `opp-hz`/clock count, malformed `required-opps`, bad supply element counts, unsupported hardware masks, and lazy required-table resolution.
