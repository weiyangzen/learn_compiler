# Research: sources/linux/drivers/cpufreq/qoriq-cpufreq.c

## Purpose
- Provides cpufreq support for Freescale/NXP QorIQ SoCs by switching the CPU clock's parent among multiple source clocks.
- Builds a per-policy frequency table directly from the CPU clock's parent list.

## Important APIs/Data Structures
- `struct cpu_data`: stores parent clock pointers and the generated frequency table.
- `get_bus_freq()`, `cpu_to_clk()`, `set_affected_cpus()`, `freq_table_redup()`, and `freq_table_sort()`.
- `struct cpufreq_driver qoriq_cpufreq_driver`.

## Control Flow
- Platform probe first checks a blacklist of clockgen compatibles that are affected by erratum A-008083 and disables the driver if matched.
- `qoriq_cpufreq_cpu_init()` gets the CPU clock from the OF CPU node, enumerates all parent clocks, converts each parent rate into a cpufreq table entry, deduplicates and sorts the table, then marks all CPUs sharing the same clock.
- `qoriq_cpufreq_target()` looks up the chosen parent and calls `clk_set_parent(policy->clk, parent)`.
- Teardown frees the parent array and generated frequency table.

## Dependencies
- OF CPU nodes and clock providers.
- Common clock framework parent enumeration APIs.
- Bus-frequency discovery from either DT or a named platform clock.

## Integration Points
- Registers as `"qoriq_cpufreq"`.
- Exposes itself as a cooling-capable cpufreq driver.
- Uses a small platform driver wrapper purely to gate registration on errata/device presence.

## Risks
- Frequency correctness depends on parent clock rates and parent-switch semantics rather than direct rate programming.
- Duplicate/unsorted parent frequencies are cleaned up manually, so unusual clock topologies need careful review.
- Erratum handling is denylist-based; unsupported SoCs outside the list would not be automatically excluded.

## Test/Build Signals
- Successful probe prints `"Freescale QorIQ CPU frequency scaling driver"`.
- The blacklist path logs that the driver is disabled due to erratum A-008083.
