# Research: sources/linux/drivers/cpufreq/tegra20-cpufreq.c

## Purpose
This driver is an OPP-filtering wrapper for Tegra20-class systems. It derives hardware version bits from Tegra fuse data, applies them to CPU0’s OPP set, and then instantiates `cpufreq-dt`.

## Important APIs/Data Structures
- `cpu0_node_has_opp_v2_prop()` gates the driver on modern OPP-v2 DT data.
- `versions[2]` carries process/speedo identifiers used as `supported_hw`.
- `tegra20_cpufreq_put_supported_hw()` and `tegra20_cpufreq_dt_unregister()` are cleanup actions registered with devres.
- `tegra20_cpufreq_probe()` is the only substantial function; it programs OPP constraints and creates `cpufreq-dt`.

## Control Flow
- Probe first rejects legacy DTs without `operating-points-v2`.
- It derives the two version words from `tegra_sku_info`, with slightly different fields for Tegra20 versus later compatible families.
- It applies `dev_pm_opp_set_supported_hw()` on CPU0, registers devm cleanup, creates `cpufreq-dt`, and registers another cleanup action for the helper platform device.

## Dependencies
- Tegra fuse/common SoC data from `<soc/tegra/common.h>` and `<soc/tegra/fuse.h>`.
- OPP core.
- Generic `cpufreq-dt`.

## Integration Points
- Converts SoC fuse information into `opp-supported-hw` filtering.
- Leaves all actual policy and transition work to `cpufreq-dt`.
- Uses devm actions to unwind both OPP config and the spawned helper device.

## Risks
- Requires correct OPP-v2 DT data; otherwise it hard-fails and instructs users to update the device tree.
- Applies filtering only via CPU0, assuming a homogeneous CPU policy domain.
- Exposed frequencies are entirely determined by the DT OPP table after filtering.

## Test/Build Signals
- Built as the `tegra20-cpufreq` platform driver.
- Success signals are `supported_hw` configuration and successful `cpufreq-dt` registration.
- The most important negative signal is the explicit `operating points not found` error for outdated DTs.
