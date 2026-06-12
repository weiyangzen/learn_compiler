# Research: sources/linux/tools/perf/arch/x86/util/pmu.c

## Purpose
This file provides x86-specific PMU initialization for perf. It marks Intel PT/BTS PMUs as selectable AUX trace sources, selects vendor-specific memory event tables, and adjusts Granite Rapids uncore CHA/IMC CPU masks for sub-NUMA clustering.

## Important APIs/Data Structures
- `perf_pmu__arch_init(struct perf_pmu *pmu)` is the exported architecture hook.
- `x86__is_intel_graniterapids()` caches CPUID-family matching for Granite Rapids.
- `read_sysfs_cpu_map()`, `snc_nodes_per_l3_cache()`, and `num_chas()` gather topology from sysfs.
- `uncore_cha_snc()`, `uncore_imc_snc()`, and `uncore_cha_imc_compute_cpu_adjust()` compute SNC indexes and CPU offsets.
- `gnr_uncore_cha_imc_adjust_cpumask_for_snc()` rewrites PMU CPU maps for uncore display and aggregation.

## Control Flow
For every PMU, initialization first recognizes Intel PT and BTS by name, enabling AUX trace handling and PT default config. AMD systems only continue for `ibs_op`, where the base AMD memory-event table is selected and optionally replaced by the latency-aware table if PMU caps expose `ldlat=1`. Non-AMD core PMUs receive Intel memory-event tables, preferring the AUX table if `mem-loads-aux` exists. On Intel Granite Rapids uncore PMUs, CHA and IMC names trigger SNC cpumask adjustment: the code computes an SNC index, caches adjusted maps per SNC, shifts socket-first CPUs by the first CPU of the relevant NUMA node, and replaces `pmu->cpus`.

## Dependencies
The file depends on perf PMU/PMU-list utilities, Intel PT/BTS constants and default-config function, x86 memory-event tables, CPUID/vendor helpers from util env/header paths, sysfs and `io_dir` helpers, and internal cpumap reference-counting APIs.

## Integration Points
Perf PMU discovery calls `perf_pmu__arch_init()` to decorate generic `struct perf_pmu` objects. Intel PT setup later calls into `intel_pt.c`; memory profiling consumes `pmu->mem_events`; stat aggregation and per-node reporting consume the adjusted `pmu->cpus` maps.

## Risks
The SNC logic assumes specific Granite Rapids CHA numbering, IMC numbering, cpumask shape, and NUMA node layout. `snc_nodes_per_l3_cache()` divides CPU-map sizes and depends on successful sysfs reads. Some range checks are defensive but fall back to SNC0, which can silently skip adjustment. Static caches assume topology and CPUID do not change while perf runs.

## Test/Build Signals
Build signals include x86 perf PMU compilation with Intel PT/BTS and memory-event tables. Runtime signals include PT/BTS PMUs marked selectable, AMD IBS memory events selected correctly, Intel `mem-loads-aux` detection, and corrected per-node uncore placement on Granite Rapids SNC systems.
