# Research: sources/linux/drivers/cpufreq/armada-8k-cpufreq.c

## Purpose
`armada-8k-cpufreq.c` synthesizes a simple OPP table for Armada 8K CPUs by taking the current clock rate and creating integer-divider frequencies, marks clusters that share a clock, and then spawns the generic `cpufreq-dt` platform device.

## Important APIs/data structures
- `opps_div[] = {1, 2, 3, 4}`: divider list used to create supported frequencies.
- `struct freq_table`: remembers each CPU device and the runtime-created OPP frequencies so they can be removed later.
- Main helpers:
  - `armada_8k_get_sharing_cpus()`
  - `armada_8k_add_opp()`
  - `armada_8k_cpufreq_free_table()`

## Control flow
- `armada_8k_cpufreq_init()` is the module init path.
- It verifies a supported CPU-clock OF node exists, allocates bookkeeping for all possible CPUs, and iterates clusters by clock identity:
  - for a representative CPU, it reads the current CPU clock rate
  - adds four OPPs corresponding to full-rate and integer divisions
  - discovers all CPUs sharing that clock and marks them as shared in the OPP layer
  - removes those CPUs from the work mask.
- After all OPPs are created, it registers `"cpufreq-dt"` as a simple platform device and stores the OPP bookkeeping in that device’s driver data.
- Exit unregisters the child device and removes all runtime OPPs.

## Dependencies
- Depends on CPU clocks, OPP framework, OF matching, and the generic `cpufreq-dt` driver being available.
- Does not implement a cpufreq driver directly.

## Integration points
- The integration point is `platform_device_register_simple("cpufreq-dt", ...)`.
- Uses `dev_pm_opp_set_sharing_cpus()` so the generic driver sees correct policy sharing.

## Risks
- The supported frequency set is inferred from the current clock rate and fixed dividers rather than from firmware/DT constraints.
- Clock identity is used as the cluster-sharing test; incorrect clock topology modeling would create wrong OPP sharing domains.
- OPP addition failure for any CPU aborts the whole init path.

## Test/build signals
- Straightforward `module_init`/`module_exit` lifecycle.
- OF presence of `"marvell,ap806-cpu-clock"` or `"marvell,ap807-cpu-clock"` is the primary enablement signal.
- Runtime logs surface missing CPU devices or clocks.
