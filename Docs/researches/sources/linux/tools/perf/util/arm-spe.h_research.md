# Research: sources/linux/tools/perf/util/arm-spe.h

## Purpose
Declares the public Arm SPE perf integration interface and the metadata layout stored in `PERF_RECORD_AUXTRACE_INFO` private data.

## Important APIs/Data Structures
The header defines the PMU name prefix `ARM_SPE_PMU_NAME`, version-1 metadata fields (`ARM_SPE_PMU_TYPE`, `ARM_SPE_PER_CPU_MMAPS`), version-2 header fields (`ARM_SPE_HEADER_VERSION`, `ARM_SPE_HEADER_SIZE`, `ARM_SPE_PMU_TYPE_V2`, `ARM_SPE_CPUS_NUM`), and per-CPU metadata fields such as logical CPU, MIDR, PMU type, minimum interval, and event-filter capabilities. Public functions are `arm_spe_recording_init()`, `arm_spe_process_auxtrace_info()`, and `arm_spe_pmu_default_config()`.

## Control Flow
The header has no executable control flow. It establishes the metadata constants that recording code writes and decoding code reads. The decoder uses the current header version to distinguish old global metadata from newer per-CPU metadata.

## Dependencies
It forward-declares `union perf_event`, `struct perf_session`, and `struct perf_pmu`, and expects `u64`/`struct perf_event_attr` definitions through users of the header.

## Integration Points
`auxtrace.c` calls `arm_spe_process_auxtrace_info()` for `PERF_AUXTRACE_ARM_SPE`. Recording-side code can use `arm_spe_recording_init()` and `arm_spe_pmu_default_config()` to configure Arm SPE events and fill auxtrace metadata.

## Risks
Metadata field ordering is an ABI-like contract between recording and report/inject paths. Adding fields without preserving versioning and size semantics can break old perf.data decoding or CPU-specific data-source interpretation.

## Test/Build Signals
Build signals are compile-time agreement between this header, the Arm SPE recording implementation, and `arm-spe.c`. Runtime signals are successful metadata version detection and correct PMU type selection from either `ARM_SPE_PMU_TYPE` or `ARM_SPE_PMU_TYPE_V2`.
