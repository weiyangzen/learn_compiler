# Research: sources/linux/drivers/cpufreq/cpufreq_stats.c

## Purpose
This file implements per-policy frequency residency and transition statistics, exporting them through the `stats/` sysfs group under each cpufreq policy.

## Important APIs/Data Structures
- `struct cpufreq_stats` stores total transition count, last timestamp/index, state count, `time_in_state`, the deduplicated frequency table, the transition matrix, and deferred-reset state.
- Public entry points are `cpufreq_stats_create_table()`, `cpufreq_stats_free_table()`, and `cpufreq_stats_record_transition()`.
- Sysfs attributes include `total_trans`, `time_in_state`, `reset`, and `trans_table`.
- `freq_table_get_index()` maps frequencies to the stats table indices used throughout residency and transition accounting.

## Control Flow
- `cpufreq_stats_create_table()` is called by the cpufreq core after policy bring-up. It counts valid frequencies, allocates one contiguous block for all arrays, deduplicates frequencies if the table is unsorted, seeds `last_index` from `policy->cur`, and creates the `stats` sysfs group.
- Every recorded transition enters through `cpufreq_stats_record_transition()`: if a reset is pending, first zero the tables via `cpufreq_stats_reset_table()`, then update residency for the old state, advance `last_index`, increment the transition matrix, and bump `total_trans`.
- Sysfs reads of `time_in_state` and `trans_table` synthesize live values by adding elapsed time since `last_time` to the current state.
- Writes to `reset` do not clear immediately; they mark `reset_pending` and `reset_time`, and the next transition path performs the actual reset to avoid races with readers.
- `cpufreq_stats_free_table()` removes the sysfs group and frees all allocations during policy teardown.

## Dependencies
- Depends on cpufreq core policy objects, policy frequency tables, and the core calling `cpufreq_stats_record_transition()` on successful transitions.
- Uses `local_clock()`/`nsec_to_clock_t()` for time accounting and sysfs helpers for formatting.

## Integration Points
- Integrated directly into the cpufreq core: policy creation calls `cpufreq_stats_create_table()`, policy destruction calls `cpufreq_stats_free_table()`, and transition paths call `cpufreq_stats_record_transition()`.
- Userspace tools rely on the generated `stats/` sysfs files for residency and transition diagnostics.

## Risks
- The transition matrix is `state_num * state_num`; very large frequency tables can overflow a page during formatting, at which point `show_trans_table()` disables the report with `-EFBIG`.
- Reset is deferred intentionally. Changing that behavior would reopen races between transition updates and readers.
- If `policy->cur` is not present in the frequency table, `last_index` may start as `-1`, which is why the cpufreq core tries to normalize unlisted boot frequencies earlier.
- Residency is policy-level, not per-CPU within a shared policy, so consumers must not overinterpret it as per-core accounting.

## Test/Build Signals
- Build signal is that the cpufreq core links and calls these helpers successfully.
- Runtime signals are the existence and sane evolution of `stats/total_trans`, `stats/time_in_state`, and `stats/trans_table`.
- Good regressions include reset behavior under concurrent reads, shared-policy systems, unsorted frequency tables, and frequency normalization when boot firmware leaves an unlisted current rate.
