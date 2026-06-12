# Research: sources/linux/drivers/cpufreq/qcom-cpufreq-nvmem.c

## Purpose
- Adapts Qualcomm CPU OPP selection to silicon speed-bin and PVS data read from NVMEM/SMEM.
- Prepares per-CPU OPP configuration and then delegates actual DVFS policy management to the generic `cpufreq-dt` platform device.

## Important APIs/Data Structures
- `struct qcom_cpufreq_match_data`: per-SoC callbacks and power-domain naming.
- `struct qcom_cpufreq_drv` and `struct qcom_cpufreq_drv_cpu`: hold supported-hardware bits, OPP config tokens, and attached power domains.
- Version-decoding helpers such as `qcom_cpufreq_kryo_name_version()`, `qcom_cpufreq_krait_name_version()`, and IPQ-specific variants.

## Control Flow
- `qcom_cpufreq_init()` finds a matching SoC, registers the platform driver, and instantiates a matching platform device that carries the selected match data as `platform_data`.
- `qcom_cpufreq_probe()` verifies that CPU0 uses a Kryo/Krait-style OPP description, optionally reads speed-bin data from an NVMEM cell, then for every present CPU applies `dev_pm_opp_set_config()` with `supported_hw` and optional property name overrides.
- If the SoC requires power domains, the probe attaches them with `PD_FLAG_REQUIRED_OPP`.
- After OPP configuration succeeds, the driver registers a simple `"cpufreq-dt"` platform device so the generic cpufreq-dt driver can consume the prepared OPP view.
- Remove and suspend paths clean up OPP config tokens and mark PM-domain devices as wake-paths.

## Dependencies
- QCOM SMEM SoC ID access and NVMEM cells.
- OPP configuration APIs and optional genpd attachment.
- A separate `cpufreq-dt` driver instance to do the actual runtime policy work.

## Integration Points
- Registers as `"qcom-cpufreq-nvmem"`.
- Acts as a front-end configurator for `cpufreq-dt`, not as the cpufreq runtime driver itself.
- Uses SoC-compatible matching to choose the correct bin-decoding logic.

## Risks
- Incorrect speed-bin decoding would make the OPP framework expose the wrong volt/freq subset.
- The design depends on ordering with NVMEM, SMEM, PM domains, and `cpufreq-dt`, so probe deferral behavior matters.
- Cleanup must stay symmetric across all CPUs because per-CPU OPP config tokens are tracked separately.

## Test/Build Signals
- The file documents that real work happens in probe because dependencies may return `-EPROBE_DEFER`.
- `MODULE_DEVICE_TABLE(of, qcom_cpufreq_match_list)` and platform-device self-registration are the key discovery signals.
- Errors are logged for missing NVMEM cells, failed OPP config, and failed child `cpufreq-dt` device creation.
