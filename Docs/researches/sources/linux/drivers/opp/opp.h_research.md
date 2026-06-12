# Research: sources/linux/drivers/opp/opp.h

## Purpose
`opp.h` is the private header for the OPP implementation. It defines the internal object model used by `core.c`, `of.c`, `cpu.c`, and `debugfs.c`, declares shared globals, declares cross-file helper functions, and provides no-op stubs for optional OF and debugfs support.

## Important APIs and Data Structures
- `struct dev_pm_opp_icc_bw` stores average and peak interconnect bandwidth values per path.
- `struct dev_pm_opp` stores one OPP entry: list node, refcount, availability flags, dynamic/static state, turbo/suspend flags, rates, level, supplies, bandwidth, max clock latency, required OPP pointers, parent table pointer, DT node, and debugfs fields.
- `struct opp_device` associates one `struct device` with an OPP table and optionally its debugfs dentry.
- `enum opp_table_access` tracks unknown, exclusive, or shared OPP table access.
- `struct opp_table` stores the device list, OPP list, refcount, lock, OF node, parsed-static count, sharing state, current OPP/rate, suspend OPP, required OPP table/device arrays, supported hardware mask, property suffix, clock/regulator/interconnect handles, callbacks, enabled state, genpd flag, and debugfs state.
- `struct opp_config_data` records one set-config token's table pointer, applied config flags, and required-device index.
- Declarations expose internal helpers such as `_find_opp_table()`, `_add_opp_dev()`, `_opp_allocate()`, `_opp_add()`, `_opp_add_v1()`, `_add_opp_table_indexed()`, `_required_opps_available()`, OF helpers, and debugfs helpers.

## Control Flow
- The header does not execute logic directly except `lazy_linking_pending()`, which checks whether an OPP table remains on the lazy required-OPP list.
- Conditional compilation controls integration: with `CONFIG_OF`, real OF helpers are declared; otherwise inline stubs do nothing. With `CONFIG_DEBUG_FS`, real debugfs helpers are declared; otherwise inline stubs do nothing.
- Config flags determine which cleanup steps `_opp_clear_config()` in `core.c` performs.

## Dependencies
- Includes kernel device, interconnect, kref, list, limits, notifier, and public OPP headers.
- Forward-declares `struct clk` and `struct regulator` to avoid dragging clock/regulator implementation headers into every OPP file.
- Depends on public types and callbacks from `<linux/pm_opp.h>`.

## Integration Points
- All OPP implementation files share this header as the contract for private fields and helper calls.
- Debugfs stores dentries directly in `struct dev_pm_opp`, `struct opp_device`, and `struct opp_table` only under `CONFIG_DEBUG_FS`.
- OF code populates `np`, `required_opp_tables`, `required_devs`, `required_opp_count`, `is_genpd`, and `required_opps`.
- Core transition code consumes `config_clks`, `config_regulators`, `paths`, `regulators`, `clks`, `current_opp`, and `enabled`.

## Risks
- Structure fields are widely shared across OPP implementation files; changing layout or semantics can break assumptions in parser, transition, debugfs, and CPU helpers.
- `regulator_count` has sentinel values: `-1` uninitialized, `0` no voltage property, and positive for supply count. Misinterpreting it causes allocation or copy errors.
- `opp_table->clk` and `opp_table->clks` intentionally coexist for single-clock and multi-clock paths; simplifying them without updating assertions can break callers.
- The debugfs fields are conditionally present, so code outside `CONFIG_DEBUG_FS` guards must not access them.

## Test and Build Signals
- Build matrix should include `CONFIG_PM_OPP` with and without `CONFIG_OF` and `CONFIG_DEBUG_FS`.
- Compile errors in this header usually indicate cross-file contract drift, especially around `struct opp_table` fields and callback signatures.
- Runtime signals are indirect: correct OPP table refcounting, lazy required-OPP resolution, debugfs creation/removal, and regulator/clock/interconnect transitions all validate this header's object model.
