# Research: sources/linux/drivers/hwtracing/coresight/coresight-trace-id.c

## Purpose
This file implements CoreSight trace ID allocation for CPUs and system trace sources. It ensures valid trace IDs are reserved, reused, and released consistently across sysfs and perf tracing sessions.

## Important APIs/Data Structures
The shared default map is `id_map_default`, a `struct coresight_trace_id_map` with a bitmap of used IDs, per-CPU atomic ID associations, a raw spinlock, and perf session refcount. Important exported APIs include `coresight_trace_id_get_cpu_id()`, `coresight_trace_id_put_cpu_id()`, `coresight_trace_id_read_cpu_id()`, map-specific variants, `coresight_trace_id_get_system_id()`, `coresight_trace_id_get_static_system_id()`, `coresight_trace_id_put_system_id()`, `coresight_trace_id_perf_start()`, and `coresight_trace_id_perf_stop()`.

## Control Flow
CPU allocation first checks the per-CPU atomic slot. If empty, it allocates under the map lock, preferring the legacy CPU trace ID when valid and free, then stores it in the per-CPU slot. System allocation uses the same bitmap but can prefer odd IDs to avoid legacy CPU IDs or require a caller-provided static ID. Free paths validate ID range and allocation state before clearing the bitmap. Perf start increments the active session count; perf stop decrements it and releases all IDs only when the last perf session ends.

## Dependencies
The allocator depends on Linux bitmap operations, per-CPU atomics, raw spinlocks, CPU iteration helpers, CoreSight PMU trace ID map definitions, and validity constants declared in `coresight-trace-id.h`.

## Integration Points
It is used by CoreSight components that need non-CPU trace IDs, including TPDA and Trace NoC, and by CPU trace sources that need stable per-CPU IDs. Perf integration ensures IDs do not change while concurrent perf sessions are active.

## Risks
The allocator deliberately has unlocked read APIs for perf contexts, relying on session lifetime rules to keep IDs stable. Incorrect perf start/stop pairing can prematurely release all IDs or leak them. Static ID requests return `-EBUSY` for occupied valid IDs and `-EINVAL` for invalid requested IDs; callers must handle both. Debug warnings in free paths indicate serious ownership mismatches.

## Test/Build Signals
Build signals include successful export of all trace ID symbols and compilation with CoreSight PMU users. Runtime signals include stable CPU ID reuse during perf sessions, odd system ID allocation for non-CPU sources, proper release after final perf stop, and warning-free put calls for TPDA/Trace NoC removal.
