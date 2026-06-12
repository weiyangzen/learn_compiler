# Research: sources/linux/drivers/cpufreq/airoha-cpufreq.c

## Purpose
`airoha-cpufreq.c` is a thin SoC wrapper around the generic `cpufreq-dt` driver. It prepares the Airoha CPU OPP environment by attaching the required power domain and overriding OPP clock programming, then instantiates a `cpufreq-dt` platform device.

## Important APIs/data structures
- `struct airoha_cpufreq_priv`: holds the OPP config token, attached PM-domain list, and the child `cpufreq-dt` platform device.
- `airoha_cpufreq_config_clks_nop()`: a no-op `config_clks` callback used when OPP should not drive clocks directly.
- Static configuration arrays:
  - `airoha_cpufreq_clk_names[] = { "cpu", NULL }`
  - `airoha_cpufreq_pd_names[] = { "perf" }`
- Registration objects:
  - `airoha_cpufreq_driver`
  - `cpufreq_pdev` created from module init.

## Control flow
- `airoha_cpufreq_init()` checks the machine compatible string against `airoha_cpufreq_match_list`, registers the platform driver, then creates a synthetic `airoha-cpufreq` platform device carrying the matched OF data.
- `airoha_cpufreq_probe()`:
  - gets CPU0’s device
  - allocates private state
  - installs an OPP config with `dev_pm_opp_set_config()` so the OPP layer knows the CPU clock name but does not program it
  - attaches the required `"perf"` PM domain list with required-OPP semantics
  - registers a child `"cpufreq-dt"` platform device.
- `airoha_cpufreq_remove()` tears down in reverse order: unregister child `cpufreq-dt`, detach PM domains, clear OPP config.
- Module exit unregisters the synthetic platform device and driver.

## Dependencies
- Depends on the local `cpufreq-dt.h` interface and the generic `cpufreq-dt` driver being available.
- Uses PM domain and OPP infrastructure: `dev_pm_domain_attach_list()`, `dev_pm_opp_set_config()`, `dev_pm_opp_clear_config()`.
- Assumes CPU0 represents the shared CPU OPP table.

## Integration points
- Its main integration point is `platform_device_register_simple("cpufreq-dt", ...)`, which delegates actual cpufreq policy handling to `cpufreq-dt`.
- OF machine matching is intentionally blocklisted in `cpufreq-dt-platdev.c`, so this driver owns Airoha auto-probing instead of the generic path.

## Risks
- The code assumes all CPUs share the same OPP table anchored on CPU0.
- If PM-domain attachment succeeds but child device creation fails, cleanup must remain balanced; the probe path handles this explicitly.
- The no-op clock config means some other layer must own the real hardware clock transition mechanics.

## Test/build signals
- Simple module entry/exit via `module_init()` and `module_exit()`.
- Success depends on matching `"airoha,an7583"` or `"airoha,en7581"` and CPU0 existing.
- Error paths are visible through `dev_err_probe()` and standard kernel platform-device failures.
