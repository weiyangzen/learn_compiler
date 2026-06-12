# Research: sources/linux/drivers/cpufreq/apple-soc-cpufreq.c

## Purpose
`apple-soc-cpufreq.c` is a cpufreq driver for Apple SoC CPU clusters. It maps cluster-local DVFS registers plus OPP tables into cpufreq policies and supports direct p-state switching with fast-switch enabled.

## Important APIs/data structures
- `struct apple_soc_cpufreq_info`: SoC-specific register-layout metadata (`has_ps2`, masks, shifts, max pstate).
- `struct apple_cpu_priv`: per-policy private state containing CPU device, mapped DVFS register base, and SoC metadata.
- SoC tables:
  - `soc_s5l8960x_info`
  - `soc_t8103_info`
  - `soc_t8112_info`
  - `soc_default_info`
- Main callbacks:
  - `apple_soc_cpufreq_get_rate()`
  - `apple_soc_cpufreq_set_target()`
  - `apple_soc_cpufreq_fast_switch()`
  - `apple_soc_cpufreq_init()`
  - `apple_soc_cpufreq_exit()`

## Control flow
- `apple_soc_cpufreq_module_init()` only loads on `"apple,arm-platform"` machines, then registers `apple_soc_cpufreq_driver`.
- `apple_soc_cpufreq_init()` is the per-policy constructor:
  - obtains CPU device
  - adds the OPP table from DT
  - resolves the shared cluster and maps its DVFS registers via `apple_soc_cpufreq_find_cluster()`
  - marks OPP sharing across the cluster CPUs
  - creates the cpufreq table from OPPs
  - converts each OPP to a hardware p-state level stored in `freq_table[i].driver_data`
  - enables fast-switch and sets transition latency from OPP metadata or a fixed timeout.
- `apple_soc_cpufreq_set_target()` waits until the hardware command register is not busy, then writes the target p-state into the proper fields and sets the command bit.
- `apple_soc_cpufreq_get_rate()` reads current p-state from status or falls back to the command register for unknown future SoCs, then maps the p-state back to a cpufreq table entry.
- Exit frees the cpufreq table, removes OPP data, unmaps registers, and frees private memory.

## Dependencies
- OF/performance-domain discovery, OPP framework, CPU device lookup, MMIO polling, and cpufreq core.
- Relies on device-tree OPP levels to encode the hardware p-state IDs.

## Integration points
- Registers a standalone `cpufreq_driver` named `"apple-cpufreq"`.
- Integrates with thermal/EM through `CPUFREQ_IS_COOLING_DEV` and `register_em = cpufreq_register_em_with_opp`.
- The generic `cpufreq-dt-platdev.c` file blocklists Apple arm-platform systems, so this driver owns Apple probing.

## Risks
- The fallback status decoding path explicitly admits future SoCs may change register layout; command-register fallback may ignore boost-related limits.
- Hardware protocol depends on busy-bit polling and fixed timeout; if firmware/hardware stalls, transitions fail with `-EIO`.
- The code assumes OPP levels correspond exactly to hardware p-state selectors.

## Test/build signals
- Module registration is conditional on Apple machine compatibility.
- Successful policy init requires valid OPP tables and `performance-domains` wiring.
- Errors are surfaced through `dev_err()` and `-EPROBE_DEFER` when OPP tables are not ready.
