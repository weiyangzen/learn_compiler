# Research: sources/linux/drivers/cpufreq/cpufreq-dt.c

## Purpose
`cpufreq-dt.c` is the generic cpufreq driver for DT-described CPUs with OPP tables. It discovers per-policy CPU groups, initializes regulators and OPP tables, converts OPP data into cpufreq tables, and uses `dev_pm_opp_set_rate()` for transitions.

## Important APIs/data structures
- `struct private_data`: per-shared-policy data with CPU mask, CPU device, cpufreq table, and OPP/regulator bookkeeping.
- `priv_list`: global list of all initialized policy domains.
- Core functions:
  - `dt_cpufreq_early_init()`
  - `cpufreq_init()`
  - `set_target()`
  - `dt_cpufreq_probe()`
  - `dt_cpufreq_release()`
- Exported helper:
  - `cpufreq_dt_pdev_register()`
- Registered driver:
  - `dt_cpufreq_driver`

## Control flow
- `dt_cpufreq_probe()` runs when a `"cpufreq-dt"` platform device appears.
- It performs `dt_cpufreq_early_init()` for every present CPU before registering the cpufreq driver:
  - skips CPUs already covered by another shared domain
  - finds CPU device and optional regulator name
  - tells the OPP layer about regulators
  - resolves OPP-sharing CPUs from DT or falls back to all CPUs for legacy bindings
  - adds static OPP tables from DT
  - checks the resulting OPP count
  - builds the cpufreq frequency table and adds the domain to `priv_list`.
- `cpufreq_init()` then binds each cpufreq policy to the matching `private_data`, gets the CPU clock, copies the shared CPU mask, and publishes the frequency table and transition latency.
- `set_target()` simply calls `dev_pm_opp_set_rate()` on the CPU device for the selected table entry.
- Remove/unwind unregisters the cpufreq driver and frees frequency tables, OPP tables, regulators, and cpumasks.

## Dependencies
- Device-tree CPU nodes and OPP bindings.
- OPP, regulators, clocks, thermal/cooling-device support, and cpufreq core.
- Optional platform-data hooks from `cpufreq-dt.h` for intermediate clocks and suspend/resume overrides.

## Integration points
- Consumed either by `cpufreq-dt-platdev.c` auto-created devices or by SoC wrappers such as Airoha, Armada 37xx, and Armada 8K.
- Exports `cpufreq_dt_pdev_register()` so parent drivers can instantiate the platform device under their own parent device.
- Registers EM via `cpufreq_register_em_with_opp`.

## Risks
- OPP-sharing fallback for legacy bindings can over-share policies if DT is incomplete.
- The driver assumes `dev_pm_opp_set_rate()` is the correct hardware abstraction; special platforms often need wrappers precisely because this is not always enough.
- Resource cleanup spans regulators, OPP tables, cpumasks, and lists; partial-init failures depend on correct unwinding.

## Test/build signals
- `module_platform_driver(dt_cpufreq_platdrv)` is the main integration point.
- `CPUFREQ_NEED_INITIAL_FREQ_CHECK` and `CPUFREQ_IS_COOLING_DEV` indicate expected core behaviors.
- Policy init logs explicit errors when clocks, regulators, or OPP tables are missing or empty.
