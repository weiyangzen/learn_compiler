# Research: sources/linux/drivers/cpufreq/tegra186-cpufreq.c

## Purpose
This is a full custom CPUFreq driver for Tegra186. It reads BPMP firmware voltage-hint tables, exposes cluster frequency tables, programs EDVD registers for transitions, and optionally synchronizes DRAM interconnect bandwidth through the OPP core.

## Important APIs/Data Structures
- `struct tegra186_cpufreq_cpu` maps each logical CPU to a BPMP cluster ID and an EDVD MMIO offset.
- `struct tegra186_cpufreq_cluster` stores a BPMP LUT plus reference-clock/divider information.
- `struct tegra186_cpufreq_data` is the global driver state, including MMIO base and optional ICC scaling flag.
- `tegra_cpufreq_bpmp_read_lut()` issues `MRQ_CPU_VHINT` to BPMP, translates voltage-hint entries into a `cpufreq_frequency_table`, and records clock conversion parameters.
- `tegra186_cpufreq_set_target()` writes the requested EDVD value to every CPU in the policy domain.

## Control Flow
- Probe gets the BPMP handle, maps MMIO, reads one LUT per cluster, preloads each CPU’s EDVD register with the highest-table entry, detects optional OPP/ICC support on CPU0, and registers the CPUFreq driver.
- `tegra186_cpufreq_init()` groups CPUs by cluster, sets transition latency, and either cross-validates DT OPPs against the BPMP LUT or falls back to the raw LUT.
- `tegra186_cpufreq_get()` reads the current EDVD `ndiv` and converts it to kHz using the stored reference clock and divider.
- Target transitions write the LUT’s encoded voltage/frequency value to cluster CPUs and optionally call `tegra_cpufreq_set_bw()`.

## Dependencies
- CPUFreq core.
- Tegra BPMP transport and ABI headers.
- Memory-mapped EDVD registers.
- OPP core for optional interconnect scaling and DT OPP cross-validation.

## Integration Points
- Registers a standalone `cpufreq_driver` rather than spawning `cpufreq-dt`.
- Treats each hardware cluster as a shared-frequency policy domain.
- Couples CPU frequency selection with optional EMC/interconnect scaling through `dev_pm_opp_set_opp()`.

## Risks
- The BPMP LUT is authoritative; bad firmware responses directly shape exposed policy tables.
- The OPP cross-validation path disables all DT OPPs first and re-enables only LUT matches, so DT/BPMP mismatches silently reduce available states.
- Runtime bandwidth scaling is disabled permanently after OPP set failures.

## Test/Build Signals
- Built as a platform driver matched on `nvidia,tegra186-ccplex-cluster`.
- Success signals are non-empty BPMP LUTs, successful driver registration, and cluster policy creation.
- Validation should include cluster frequency reads, set/get consistency, and the optional ICC path when DT OPP data is present.
