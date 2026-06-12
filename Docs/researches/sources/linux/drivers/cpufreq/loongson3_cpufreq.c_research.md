# Research: sources/linux/drivers/cpufreq/loongson3_cpufreq.c

## Purpose
This file provides cpufreq support for Loongson-3 processors by talking to firmware through an IOCSR mailbox/service interface instead of directly programming PLL or regulator hardware.

## Important APIs/data structures
- `union smc_message` describes the 32-bit firmware mailbox command/response layout.
- `struct loongson3_freq_data` stores the default level and per-CPU frequency table allocated for a package/core group.
- `cpufreq_mutex[MAX_PACKAGES]` serializes mailbox access per package.
- Key commands include `CMD_GET_VERSION`, `CMD_SET_FEATURE`, `CMD_GET_FREQ_LEVEL_NUM`, `CMD_GET_FREQ_LEVEL_INFO`, and `CMD_SET_FREQ_INFO`.

## Control flow
- `loongson3_cpufreq_probe()` initializes per-package mutexes, verifies the firmware interface with `CMD_GET_VERSION`, enables DVFS/boost via `CMD_SET_FEATURE`, stores the platform device in driver data, and registers the cpufreq driver.
- `configure_freq_table()` lazily queries the firmware for level count, boost threshold, and each level's frequency, then builds a `cpufreq_frequency_table` with boost flags.
- `loongson3_cpufreq_cpu_init()` calls `configure_freq_table()`, sets latency and suspend frequency, copies sibling topology into the policy, and shares the same table pointer across sibling CPUs.
- `loongson3_cpufreq_target()` sends `CMD_SET_FREQ_INFO` for a frequency level index; `loongson3_cpufreq_get()` asks firmware for the current frequency in kHz.
- `loongson3_cpufreq_cpu_exit()` restores the default level on policy teardown.

## Dependencies
- LoongArch IOCSR access, package/core topology information in `cpu_data`, cpufreq core, and platform-driver plumbing.
- Requires a functioning system-management controller firmware endpoint.

## Integration points
- Registers as `platform_driver`/cpufreq driver `loongson3`.
- Uses cpufreq boost support through `.set_boost = cpufreq_boost_set_sw`.
- Shares one policy table across sibling CPUs via `topology_sibling_cpumask()`.

## Risks
- All DVFS operations depend on mailbox completion and correct firmware semantics; timeout or malformed responses map to `-EPERM`.
- Sharing one `freq_data` pointer among siblings is efficient but makes ownership/lifetime subtle.
- Probe actively enables DVFS and boost features, so behavior changes immediately once the driver binds.

## Test/build signals
- Runtime checks include version query success, DVFS feature enablement, and successful level enumeration.
- The code logs a probe banner and marks boost frequencies in the generated table, which are good observable outputs.
- Package-level mutexing and timeout loops are important concurrency/robustness areas to validate.
