# Research: sources/linux/drivers/opp/cpu.c

## Purpose
`cpu.c` provides CPU-specific convenience wrappers around the generic OPP core. It converts a CPU device's OPP list into a cpufreq frequency table, removes OPP tables across CPU masks, and records or queries which CPUs share one OPP table.

## Important APIs and Data Structures
- `dev_pm_opp_init_cpufreq_table()` allocates and fills a `struct cpufreq_frequency_table` from available OPP frequencies.
- `dev_pm_opp_free_cpufreq_table()` frees the allocated cpufreq table and clears the caller pointer.
- `_dev_pm_opp_cpumask_remove_table()` is the internal removal loop used by both generic and OF CPU helpers.
- `dev_pm_opp_cpumask_remove_table()` removes OPP tables for every CPU in a mask.
- `dev_pm_opp_set_sharing_cpus()` adds each CPU device in a mask to the source CPU's `opp_table->dev_list`.
- `dev_pm_opp_get_sharing_cpus()` returns the CPUs sharing the table into a caller-supplied `cpumask`.
- Key data structures are `struct cpufreq_frequency_table`, `struct cpumask`, `struct opp_table`, and `struct opp_device`.

## Control Flow
- The cpufreq table builder asks the core for `dev_pm_opp_get_opp_count()`, allocates `max_opps + 1` entries, then repeatedly calls `dev_pm_opp_find_freq_ceil()` with an increasing search rate. Each successful OPP populates a kHz frequency row and marks turbo OPPs with `CPUFREQ_BOOST_FREQ`; the final row gets `CPUFREQ_TABLE_END`.
- CPU mask removal iterates CPUs in the mask, obtains each CPU device with `get_cpu_device()`, and calls `dev_pm_opp_remove_table()`. The `last_cpu` argument lets callers stop before a failing CPU during unwind.
- Sharing setup finds the existing OPP table for `cpu_dev`, skips the source CPU, gets each peer CPU device, adds it via `_add_opp_dev()`, and marks `shared_opp` as `OPP_TABLE_ACCESS_SHARED`.
- Sharing query rejects unknown sharing state, clears the output mask, and either lists all devices in the table under `opp_table->lock` or returns only the source CPU for exclusive tables.

## Dependencies
- Generic OPP internals from `opp.h` and `core.c`.
- CPU and cpufreq frameworks: `<linux/cpu.h>` and `<linux/cpufreq.h>`.
- `CONFIG_CPU_FREQ` controls whether cpufreq table creation/freeing is compiled.

## Integration Points
- cpufreq drivers can use `dev_pm_opp_init_cpufreq_table()` to transform OPP state into the cpufreq driver's expected table format.
- OF helpers in `of.c` use `_dev_pm_opp_cpumask_remove_table()` for partial unwind and static table removal.
- Shared CPU policies rely on `opp_table->dev_list` representing all CPUs with common voltage/frequency constraints.

## Risks
- The cpufreq table is a snapshot. The file warns callers must refresh it after OPP enable/disable/add/remove operations.
- `dev_pm_opp_set_sharing_cpus()` logs and continues when a CPU device or `opp_device` allocation fails, so callers can receive success with partial sharing.
- CPU IDs are taken from `dev->id`; incorrect CPU device IDs would corrupt returned masks.
- Sharing must be set after a table exists; otherwise `_find_opp_table()` returns `-ENODEV`.

## Test and Build Signals
- Build with `CONFIG_PM_OPP`; cpufreq table APIs additionally require `CONFIG_CPU_FREQ`.
- Useful runtime signals include correct cpufreq table ordering, boost flags for turbo OPPs, no leaked cpufreq tables, and expected masks from `dev_pm_opp_get_sharing_cpus()`.
- Edge cases to exercise include empty OPP tables, unavailable OPPs, shared and exclusive CPU tables, partial CPU-mask failures, and removing tables after a failed multi-CPU add.
