# Research: sources/linux/tools/perf/util/s390-cpumsf.h

## Purpose
`s390-cpumsf.h` declares the public hooks for s390 CPU Measurement Sampling Facility auxtrace recording and reporting support.

## Important APIs/data structures
The header forward-declares `union perf_event`, `struct perf_session`, and `struct perf_pmu`. It declares `s390_cpumsf_recording_init` for record-side auxtrace setup and `s390_cpumsf_process_auxtrace_info` for report-side auxtrace initialization.

## Control flow
Recording code calls `s390_cpumsf_recording_init` with an error pointer and PMU. Reporting code calls `s390_cpumsf_process_auxtrace_info` when an AUXTRACE_INFO record identifies s390 CPUMSF data; that function installs auxtrace callbacks into the session.

## Dependencies
The declarations depend on perf auxtrace recording types and session/event types supplied by includers.

## Integration points
This is the public boundary between s390-specific CPUMSF support and generic perf record/report auxtrace infrastructure.

## Risks
The header does not expose the auxtrace state structure, so callers must treat setup as opaque and rely on return codes. Record-side implementation is outside this listed file set, so compatibility depends on matching definitions elsewhere.

## Test/build signals
Build signals include successful s390 perf auxtrace compilation and correct linkage of both declared functions. Runtime signals are successful CPUMSF record initialization and AUXTRACE_INFO processing.
