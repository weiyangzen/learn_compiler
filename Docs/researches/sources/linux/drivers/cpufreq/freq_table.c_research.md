# Research: sources/linux/drivers/cpufreq/freq_table.c

## Purpose
This file provides shared helpers for cpufreq drivers that expose discrete frequency tables. It validates tables, derives policy min/max bounds, resolves targets in sorted or unsorted tables, and exports sysfs views of available normal and boost frequencies.

## Important APIs/Data Structures
- Core exported helpers include `cpufreq_frequency_table_verify()`, `cpufreq_generic_frequency_table_verify()`, `cpufreq_table_index_unsorted()`, `cpufreq_frequency_table_get_index()`, and `cpufreq_table_validate_and_sort()`.
- `cpufreq_frequency_table_cpuinfo()` derives `policy->cpuinfo.min_freq`, `policy->cpuinfo.max_freq`, `policy->min`, and `policy->max` from valid table entries while respecting boost enablement.
- `cpufreq_freq_attr_scaling_available_freqs` and `cpufreq_freq_attr_scaling_boost_freqs` are defined here for the core to publish in policy sysfs.
- `policy->freq_table_sorted` is set here to ascending, descending, or unsorted.

## Control Flow
- Drivers typically set `policy->freq_table` before calling into the core. The core then invokes `cpufreq_table_validate_and_sort()`, which runs `cpufreq_frequency_table_cpuinfo()`, marks boost support, and determines whether the table is sorted.
- Policy verification runs through `cpufreq_frequency_table_verify()`, which clamps requested min/max into the driver's valid table range without exceeding hardware limits.
- When an unsorted table must satisfy a target, `cpufreq_table_index_unsorted()` scans all valid entries, applying `CPUFREQ_RELATION_H`, `L`, or `C` rules to select an optimal or suboptimal fallback index.
- `cpufreq_frequency_table_get_index()` is a direct frequency-to-index lookup used by the core and stats code.
- Sysfs reads for available frequencies use `show_available_freqs()`, filtering normal versus boost entries.

## Dependencies
- Depends on the cpufreq core's frequency-table macros and policy structures from `<linux/cpufreq.h>`.
- Boost behavior is coupled to `cpufreq_boost_enabled()` and `policy->boost_enabled`, which are maintained in the cpufreq core.

## Integration Points
- Used by many table-backed cpufreq drivers in this directory through `cpufreq_generic_frequency_table_verify()` and by the core through `cpufreq_table_validate_and_sort()`.
- The cpufreq core exposes the sysfs attributes defined here and caches resolved table indices during target selection.
- `cpufreq_stats.c` also relies on table structure and frequency/index mappings originating here.

## Risks
- Duplicate frequencies are treated as an error during sortedness detection; changing that behavior would affect stats generation and index resolution assumptions elsewhere.
- Boost-aware min/max derivation is policy-sensitive; a bug here can leak unavailable boost entries into normal operation or hide legal non-boost rates.
- `cpufreq_table_index_unsorted()` implements nuanced fallback behavior for different relation types. Simplification can subtly alter driver target choices.

## Test/Build Signals
- Build signal is broad: many cpufreq drivers depend on these helpers and will fail to link if contracts change.
- Runtime signals include correct `scaling_available_frequencies`/`scaling_boost_frequencies`, sensible policy min/max derivation, and stable target resolution on both sorted and unsorted tables.
- Good regressions include duplicate entries, boost-only entries, descending tables, and out-of-range policy verification requests.
