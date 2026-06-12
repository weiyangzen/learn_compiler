# Research: sources/linux/tools/perf/arch/arm/util/pmu.c

## Purpose
Applies ARM/ARM64-specific PMU initialization for perf, marking AUX trace PMUs selectable and correcting CPU maps.

## Important APIs/Data Structures
- `perf_pmu__arch_init(struct perf_pmu *pmu)` is the architecture hook.
- It recognizes `CORESIGHT_ETM_PMU_NAME`, `ARM_SPE_PMU_NAME`, and `HISI_PTT_PMU_NAME`.
- It assigns default config callbacks and memory event tables where appropriate.

## Control Flow
The hook checks PMU names, marks supported trace PMUs as `auxtrace` and `selectable`, sets default config callbacks, and on aarch64 handles SPE/PTT extras. It then intersects the PMU CPU map with online CPUs and replaces `pmu->cpus`.

## Dependencies
Depends on CoreSight PMU constants, perf PMU/cpumap utilities, ARM SPE and HiSilicon PTT headers, and ARM64 memory event definitions.

## Integration Points
Called during perf PMU discovery/initialization. Enables later `auxtrace_record__init()` selection and default event configuration.

## Risks
Name-prefix matching must track kernel PMU naming. CPU map replacement assumes ownership of `pmu->cpus` and `online` references is correctly managed.

## Test/Build Signals
`perf list`/record should show selectable AUX trace PMUs on supported systems. CPU maps should exclude offline CPUs after initialization.
