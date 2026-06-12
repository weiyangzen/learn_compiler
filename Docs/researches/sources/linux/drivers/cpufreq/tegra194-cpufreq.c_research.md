# Research: sources/linux/drivers/cpufreq/tegra194-cpufreq.c

## Purpose
This is the newer Tegra CPUFreq driver family for Tegra194, Tegra234, and Tegra238. It combines BPMP-provided frequency limits, per-SoC register/system-register programming backends, measured frequency reconstruction, and optional OPP-based interconnect scaling.

## Important APIs/Data Structures
- `struct tegra_cpufreq_ops` abstracts SoC-specific operations for reading counters, mapping CPU/cluster IDs, and getting/setting `ndiv`.
- `struct tegra_cpufreq_soc` describes cluster topology and counter-register layout for each supported SoC.
- `struct tegra194_cpufreq_data` holds MMIO base, one LUT per cluster, optional ICC state, and per-CPU physical-ID/register metadata.
- `tegra_cpufreq_bpmp_read_lut()` issues `MRQ_CPU_NDIV_LIMITS` and synthesizes a discrete `cpufreq_frequency_table`.
- `tegra194_calculate_speed()` reconstructs actual frequency from hardware counters via a per-CPU workqueue.

## Control Flow
- Probe resolves SoC match data, allocates per-cluster/per-CPU state, maps registers if needed, acquires BPMP, creates the counter workqueue, reads each cluster LUT, stores physical IDs for every possible CPU, optionally enables ICC scaling, and registers the CPUFreq driver.
- `tegra194_cpufreq_init()` groups CPUs by cluster, sets transition latency, and either builds an OPP-filtered table or uses the raw BPMP LUT.
- `tegra194_cpufreq_set_target()` writes `ndiv` requests through SoC-specific ops; some SoCs use system registers and some MMIO scratch registers.
- `tegra194_get_speed()` compares counter-derived frequency with the last written table value and snaps to the table entry when the delta is acceptable.

## Dependencies
- CPUFreq core and optional cooling-device support.
- Tegra BPMP firmware interface.
- SoC-specific system registers or MMIO counter blocks.
- OPP core for optional DT cross-validation and interconnect scaling.

## Integration Points
- One driver binary supports multiple SoCs via `of_match_table` data.
- Frequency requests and frequency observation are both part of the driver contract, unlike simpler table-only drivers.
- The driver keeps per-cluster policies and uses `CPUFREQ_CONST_LOOPS`, `CPUFREQ_NEED_INITIAL_FREQ_CHECK`, and cooling integration flags.

## Risks
- The implementation is significantly more complex than earlier Tegra drivers: firmware tables, topology mapping, workqueue-based measurement, and heterogeneous SoC backends all have to align.
- Counter-based speed reconstruction is approximate and explicitly tolerates deltas before warning.
- Like Tegra186, the DT OPP cross-validation path can reduce exposed states when firmware and DT disagree.

## Test/Build Signals
- Built as a platform driver for `nvidia,tegra194-ccplex`, `nvidia,tegra234-ccplex-cluster`, and `nvidia,tegra238-ccplex-cluster`.
- Good signals are successful BPMP LUT creation, workqueue allocation, cluster policy setup, and set/get consistency under load.
- Stress paths include suspend-like CPU hotplug events, repeated frequency reads, and optional ICC bandwidth scaling.
