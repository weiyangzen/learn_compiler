# Research: sources/llvm-project/lldb/source/Plugins/Process/Linux/IntelPTSingleBufferTrace.cpp

## Purpose
Implements a single perf-event-backed Intel PT trace buffer. It reads Intel PT sysfs configuration, creates perf attributes, maps AUX buffers, and exposes pause/resume and binary trace retrieval.

## Important APIs/data structures
Top-level helpers read Intel PT configuration files under `/sys/bus/event_source/devices/intel_pt`. `GeneratePerfEventConfigValue` encodes TSC and PSB period options into `perf_event_attr.config`. `IntelPTSingleBufferTrace` stores one `PerfEvent` and reports AUX buffer size and trace bytes.

## Control flow
`Start` validates trace size as a power of two at least 4096 bytes, rounds to page count, builds the Intel PT perf configuration, applies disabled state, optionally switches pid to a cgroup fd with `PERF_FLAG_PID_CGROUP`, initializes `PerfEvent`, and maps metadata plus AUX buffers. `GetIptTrace` reads the read-only AUX buffer, relying on the perf event wrapper to provide a safe snapshot.

## Dependencies
The file depends on Linux perf event ABI version `PERF_ATTR_SIZE_VER5`, sysfs Intel PT event metadata, LLVM memory buffers and math helpers, `PerfEvent`, POSIX page size, and LLDB trace packet request fields.

## Integration points
Thread collections and per-core process tracing both create `IntelPTSingleBufferTrace` instances. `IntelPTCollector::IsSupported` uses `GetIntelPTOSEventType` as the feature probe.

## Risks
Intel PT is unavailable when the kernel headers or runtime sysfs files are missing. Invalid sysfs contents produce explicit errors. Cgroup tracing repurposes the tid argument as a file descriptor, so the flag must be set consistently. Trace size validation rejects non-power-of-two sizes and small buffers.

## Test/build signals
Build on systems without `PERF_ATTR_SIZE_VER5` should return a not-supported error path. Runtime tests should cover sysfs parsing, invalid PSB periods, cgroup and non-cgroup startup, buffer size validation, pause/resume, and binary data extraction.
