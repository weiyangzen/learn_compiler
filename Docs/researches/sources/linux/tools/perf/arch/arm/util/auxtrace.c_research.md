# Research: sources/linux/tools/perf/arch/arm/util/auxtrace.c

## Purpose
Selects the correct ARM AUX trace recorder for perf record events and provides 32-bit ARM-compatible AUX mmap head/tail accessors.

## Important APIs/Data Structures
- `find_all_arm_spe_pmus()` discovers per-CPU ARM SPE PMUs by name.
- `find_all_hisi_ptt_pmus()` scans event source devices for HiSilicon PTT PMUs.
- `find_pmu_for_event()` matches an event selector to known PMU types.
- `auxtrace_record__init()` returns a CoreSight ETM, ARM SPE, or HiSilicon PTT recorder.
- `compat_auxtrace_mmap__read_head()` and `compat_auxtrace_mmap__write_tail()` use `ldrd`/`strd` on 32-bit ARM.

## Control Flow
Initialization discovers available PMUs, scans the event list for matching AUX trace events, rejects concurrent different AUX tracers, dispatches to the matching recorder initializer, or returns NULL with `err=0` if no tracer is selected. ARM-only compat helpers atomically access 64-bit AUX pointers.

## Dependencies
Depends on perf PMU/event/evlist/auxtrace utilities, sysfs event source scanning, CoreSight ETM, ARM SPE, and HiSilicon PTT headers.

## Integration Points
Used by perf record's AUX trace setup path on ARM/ARM64. It bridges event selection to concrete auxtrace recorder implementations.

## Risks
Memory allocated for PMU arrays must be freed; early errors can leave `err` set by discovery helpers. Concurrent AUX tracing is explicitly unsupported. Name matching depends on PMU naming conventions.

## Test/Build Signals
Selecting multiple AUX trace PMUs prints `Concurrent AUX trace operation not currently supported`. No matching tracer should leave perf record usable with `err=0` and NULL recorder.
