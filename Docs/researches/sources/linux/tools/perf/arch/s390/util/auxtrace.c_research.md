# Research: sources/linux/tools/perf/arch/s390/util/auxtrace.c

## Purpose
- Configures s390 CPU Measurement Sampling Facility diagnose-mode events for perf auxtrace recording.

## Important APIs/Data Structures
- `auxtrace_record__init()` detects the combined-sampling config and returns an auxtrace recorder.
- `cpumsf_recording_options()` enables full auxtrace and sizes AUX mmap pages based on requested frequency.
- `cpumsf_info_fill()` emits `PERF_AUXTRACE_S390_CPUMSF`.
- `PERF_EVENT_CPUM_SF_DIAG` identifies the diagnose-mode event that needs AUX buffers.

## Control Flow
- Initialization returns NULL for empty evlists or evlists without the diagnose sampling config.
- When found, the event is marked for AUX mmap and an auxtrace record is allocated with callback hooks.
- Default AUX pages scale from 128 pages at 4000 Hz and are rounded up to a power of two.

## Dependencies
- Depends on perf evlist/evsel, auxtrace, record options, and s390 CPU-MF event config constants.
- Uses power-of-two rounding helpers and standard allocation.

## Integration Points
- Connects s390 CPUMSF diagnose sampling to the generic perf auxtrace machinery.
- The emitted auxtrace type lets downstream tooling choose the s390 decoder.

## Risks
- Only the exact diagnose config triggers AUX setup; aliases must resolve before this hook.
- AUX buffer sizing scales by requested frequency but still may underfit bursty sampling workloads.

## Test/Build Signals
- Build signal is successful s390 perf auxtrace compilation.
- Runtime signal is diagnose-mode sampling producing AUXTRACE type `PERF_AUXTRACE_S390_CPUMSF`.
