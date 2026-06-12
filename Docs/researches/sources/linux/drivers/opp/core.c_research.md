# Research: sources/linux/drivers/opp/core.c

## Purpose
`core.c` is the central implementation of the Linux OPP framework. It owns global OPP table registration, per-device OPP storage, OPP lookup helpers, transition sequencing, dynamic OPP addition/removal, config-token lifetime management, notifier dispatch, and resource programming for clocks, regulators, interconnect bandwidth, PM-domain levels, and required OPPs.

## Important APIs and Data Structures
- Global state: `opp_tables` is the root list of all `struct opp_table` objects, protected by `opp_table_lock`; `opp_tables_busy` serializes table creation without holding the global lock across framework calls; `opp_configs` is an xarray allocator for `dev_pm_opp_set_config()` tokens.
- Lookup/export APIs include `dev_pm_opp_find_freq_exact()`, indexed variants, ceil/floor frequency helpers, level and bandwidth finders, `dev_pm_opp_find_key_exact()`, and getters for voltage, supplies, power, bandwidth, level, required pstate, transition latency, suspend OPP, and OPP count.
- Transition APIs are `dev_pm_opp_set_rate()` and `dev_pm_opp_set_opp()`, backed by `_set_opp()`.
- Lifetime APIs include `dev_pm_opp_get_opp_table()`, `dev_pm_opp_get_opp_table_ref()`, `dev_pm_opp_put_opp_table()`, `dev_pm_opp_get()`, `dev_pm_opp_put()`, `dev_pm_opp_remove()`, `dev_pm_opp_remove_all_dynamic()`, and `dev_pm_opp_remove_table()`.
- Configuration APIs include `dev_pm_opp_set_config()`, `dev_pm_opp_clear_config()`, `devm_pm_opp_set_config()`, and helper setup for clocks, regulators, supported hardware, property suffixes, regulator callbacks, and required devices.
- Internal structures come from `opp.h`: `struct opp_table`, `struct dev_pm_opp`, `struct opp_device`, and `struct opp_config_data`.

## Control Flow
- Table discovery starts in `_find_opp_table()`, which validates the device, takes `opp_table_lock`, and searches `opp_tables` for an `opp_device` matching the target device.
- Table creation goes through `_add_opp_table_indexed()`. It first checks for an existing table, waits if another creator is active, tries `_managed_opp()` for shared DT tables, otherwise allocates a fresh table with `_allocate_opp_table()`, then optionally resolves a clock via `_update_opp_table_clk()`.
- OPP lookup is implemented through generic key walkers: `_opp_table_find_key()` and `_find_key()` read an OPP key, compare exact/ceil/floor, take an OPP reference before returning, and update caller-supplied key values for rounded lookups.
- OPP transition in `_set_opp()` first discovers `current_opp` if needed, compares old/new ordering with `_opp_compare_key()`, and then sequences resources. Scaling up sets required OPPs, PM-domain level, interconnect bandwidth, and regulators before clocks; scaling down changes clocks first, then regulators, bandwidth, level, and required OPPs in reverse order.
- `dev_pm_opp_set_rate()` resolves a target frequency by `clk_round_rate()`, finds the ceiling OPP, and passes both the OPP and rounded clock rate into `_set_opp()`. Empty OPP tables with only a clock are treated as a `clk_set_rate()` equivalent.
- OPP insertion uses `_opp_allocate()` to allocate one object with trailing supplies, rates, and bandwidth arrays, `_opp_add()` to keep `opp_list` ordered by rate/bandwidth/level, duplicate detection in `_opp_is_duplicate()`, debugfs creation, regulator support filtering, and required-OPP availability propagation.
- Removal is refcount driven. `dev_pm_opp_put_opp_table()` uses `kref_put_mutex()` and `_opp_table_kref_release()`; `dev_pm_opp_put()` uses `_opp_kref_release()`, which unlinks the OPP, notifies removal, clears OF/debugfs state, and frees memory.

## Dependencies
- Kernel frameworks: clock, regulator, PM domain, interconnect, notifier, xarray, device core, list/kref/mutex helpers.
- Internal OPP files: `opp.h` for shared structures and prototypes, `of.c` via `_of_init_opp_table()`, `_managed_opp()`, `_of_clear_opp_table()`, and `_of_clear_opp()`, and `debugfs.c` via `opp_debug_*()` when enabled.
- Public OPP definitions come from `<linux/pm_opp.h>`, including `struct dev_pm_opp_config`, `struct dev_pm_opp_data`, supply structs, event IDs, and callback typedefs.

## Integration Points
- CPU frequency and device drivers call exported lookup/config/transition APIs.
- DT parsing in `of.c` populates static OPPs and required OPP relationships consumed here.
- `cpu.c` uses `_find_opp_table()`, `_add_opp_dev()`, and `dev_pm_opp_remove_table()` for CPU sharing helpers.
- Platform-specific regulator drivers, such as `ti-opp-supply.c`, register `config_regulators` callbacks through the OPP config path.
- Notifier clients observe `OPP_EVENT_ADD`, `OPP_EVENT_REMOVE`, `OPP_EVENT_ENABLE`, `OPP_EVENT_DISABLE`, and `OPP_EVENT_ADJUST_VOLTAGE`.

## Risks
- Ordering in `_set_opp()` is safety-critical: changing the up/down sequencing can cause voltage, bandwidth, or PM-domain under-provisioning during transitions.
- `opp_tables_busy` uses a busy-wait loop with `cpu_relax()`; errors in table creation paths could leave future creators spinning.
- Config clearing is coarse: the first clear can release shared table configuration while later tokens only drop references, so unbalanced token use can corrupt device assumptions.
- Many helpers assume OPP lists are sorted and protected by `opp_table->lock`; insertion or comparison changes can break ceil/floor lookups.
- Refcount release paths intentionally drop locks before debugfs/framework operations. Moving calls under locks risks lock inversions.
- Some public getters return `0` for invalid OPPs, which can hide configuration errors if callers treat zero as a valid absent value.

## Test and Build Signals
- Built when `CONFIG_PM_OPP` selects `drivers/opp/` from the drivers Makefile.
- Compile coverage needs `CONFIG_PM_OPP`, with useful variants for `CONFIG_OF`, `CONFIG_DEBUG_FS`, regulators, interconnect, PM domains, and clocks.
- Runtime signals include OPP notifier activity, debugfs `/sys/kernel/debug/opp` entries, successful `dev_pm_opp_set_rate()` transitions, and absence of regulator/clock/bandwidth error logs.
- Regression tests should cover duplicate OPP insertion, ceil/floor lookup rounding, static and dynamic removal, `dev_pm_opp_set_config()`/clear balancing, empty OPP table clock-only behavior, and required-OPP lazy-link handling.
