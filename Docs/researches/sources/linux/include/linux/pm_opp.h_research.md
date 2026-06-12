# Research: sources/linux/include/linux/pm_opp.h

## Purpose
Declares the generic Operating Performance Points API for devices that scale frequency, voltage, bandwidth, power, performance level, clocks, and regulators.

## Important APIs/data structures
Primary structures include `struct dev_pm_opp_supply`, `struct dev_pm_opp_config`, `struct dev_pm_opp_data`, and `struct dev_pm_opp_key`. Exported operations include OPP table references, OPP count and latency queries, frequency/level/bandwidth lookup, dynamic add/remove, voltage adjustment, enable/disable, notifier registration, `dev_pm_opp_set_config()`, clock/regulator configuration, required-OPP translation, `dev_pm_opp_set_rate()`, cpufreq table helpers, OF table parsing, energy model registration, and cleanup helpers.

## Control flow
A driver configures the OPP table, loads static or OF-backed entries, finds a target OPP by key/frequency/level, then asks the framework to set the rate or OPP. Cleanup releases tables, cpufreq tables, and configuration tokens.

## Dependencies
The header uses cleanup helpers, energy model declarations, error pointers, notifiers, and forward declarations for clocks, regulators, cpufreq tables, devices, cpumasks, and OF nodes.

## Integration points
It connects cpufreq, devfreq-like drivers, generic PM domains, regulator and clock frameworks, interconnect bandwidth, OF firmware data, and the energy model.

## Risks
Disabled `CONFIG_PM_OPP` stubs mix `ERR_PTR(-EOPNOTSUPP)`, `-EOPNOTSUPP`, `-EINVAL`, zero, and false. Callers must handle OPP references with `dev_pm_opp_put()` and must not assume a frequency-only key is unique when indexed clocks, levels, or bandwidth are used.

## Test/build signals
Compile with and without `CONFIG_PM_OPP`, `CONFIG_CPU_FREQ`, and `CONFIG_OF`; runtime tests should exercise OPP lookup, regulator/clock transition failures, notifier events, and cleanup token paths.
