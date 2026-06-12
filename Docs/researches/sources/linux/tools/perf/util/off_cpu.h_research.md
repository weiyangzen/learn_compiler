# Research: sources/linux/tools/perf/util/off_cpu.h

## Purpose
`off_cpu.h` declares the off-CPU profiling interface and constants used to synthesize or record off-CPU time data in perf.

## Important APIs/data structures
The header defines `OFFCPU_EVENT` as `"offcpu-time"`, `OFFCPU_SAMPLE_TYPES` as a fixed sample mask including identifier, IP, TID, time, callchain, cgroup, and CPU, `OFFCPU_SAMPLE_PERIOD` as 1, and `OFFCPU_THRESH` as a 500 ms threshold. It declares `off_cpu_prepare(struct evlist *, struct target *, struct record_opts *)` and `off_cpu_write(struct perf_session *)`.

## Control flow
Recording code prepares off-CPU support by passing the active evlist, target, and record options to `off_cpu_prepare`. Later session writing calls `off_cpu_write` to emit the off-CPU data into the perf session.

## Dependencies
It depends on Linux perf event sample type definitions and forward-declares perf session, evlist, target, and record option structures.

## Integration points
This header is consumed by perf record/session code that supports off-CPU analysis. The constants are part of the contract between off-CPU event setup and later data writing.

## Risks
The sample type mask is a hard contract; consumers expecting missing fields will break if it diverges from writer behavior. The threshold value affects what off-CPU intervals are captured or emitted.

## Test/build signals
Build signals come from files implementing and using these prototypes. Runtime signals are successful off-CPU recording, correct sample fields in generated perf data, and report-side interpretation of `"offcpu-time"`.
