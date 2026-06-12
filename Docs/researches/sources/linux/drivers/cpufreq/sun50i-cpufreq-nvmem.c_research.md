# Research: sources/linux/drivers/cpufreq/sun50i-cpufreq-nvmem.c

## Purpose
This driver reads Allwinner SoC speed-bin information from NVMEM/efuse storage, converts it into OPP constraints, and then instantiates `cpufreq-dt`. It is an OPP-filtering shim rather than a full custom frequency-switching implementation.

## Important APIs/Data Structures
- `struct sunxi_cpufreq_data` supplies the SoC-specific `efuse_xlate()` function.
- `sun50i_h6_efuse_xlate()`, `sun50i_a100_efuse_xlate()`, and `sun50i_h616_efuse_xlate()` map raw efuse values into logical speed bins.
- `dt_has_supported_hw()` checks whether the OPP table uses `opp-supported-hw`, avoiding a configuration that would otherwise filter out every OPP.
- `sun50i_cpufreq_get_efuse()` reads the NVMEM cell from the CPU OPP node and translates it.
- `sun50i_cpufreq_nvmem_probe()` applies per-CPU OPP config and creates the `cpufreq-dt` device.

## Control Flow
- `sun50i_cpufreq_init()` machine-matches the SoC, registers the driver, and creates a helper platform device so probe can defer behind NVMEM providers.
- Probe reads CPU0’s OPP description node, matches the SoC-specific translator, reads the speed bin, optionally sets `supported_hw`, sets `prop_name` to `speedN`, applies the config to each present CPU, and finally registers `cpufreq-dt`.
- Remove unregisters `cpufreq-dt` and clears all stored OPP config tokens.

## Dependencies
- NVMEM consumer API.
- OPP core and DT OPP description helpers.
- Optional ARM SMCCC SoC revision discovery for H616/H618/H700 handling.
- Generic `cpufreq-dt`.

## Integration Points
- Consumes DT compatibles both at the machine level and at the CPU OPP-table node level.
- Coordinates with per-CPU OPP configuration and retains one token per CPU for cleanup.
- Uses probe deferral semantics to wait for NVMEM infrastructure.

## Risks
- Efuse translation tables are SoC-specific and policy-heavy; unknown bins are forced to default bin 0.
- The driver assumes the CPU OPP description node exposes a single NVMEM cell and that CPU0’s speed bin applies to all CPUs.
- If `opp-supported-hw` is inconsistently used in DT, exposed OPPs can differ from intent.

## Test/Build Signals
- Built as a module with explicit `module_init()` / `module_exit()`.
- Positive signals are successful NVMEM reads, successful `dev_pm_opp_set_config()` for each CPU, and registration of `cpufreq-dt`.
- Common failure points are missing OPP description nodes, missing NVMEM providers, or bad speed-bin translation inputs.
