# Research: sources/linux/include/trace/events/fscache.h

## Purpose
`fscache.h` defines FS-Cache tracepoints for cache, volume, cookie, active-use, access, acquisition, relinquish, invalidate, and resize state transitions.

## Important APIs/data structures
- `TRACE_SYSTEM` is `fscache`.
- Trace events: `fscache_cache`, `fscache_volume`, `fscache_cookie`, `fscache_active`, `fscache_access_cache`, `fscache_access_volume`, `fscache_access`, `fscache_acquire`, `fscache_relinquish`, `fscache_invalidate`, `fscache_resize`
- Event classes/templates: No reusable event class is declared; events are defined directly.
- `enum fscache_cache_trace`, `enum fscache_volume_trace`, `enum fscache_cookie_trace`, `enum fscache_active_trace`, and `enum fscache_access_trace` provide stable symbolic reasons; the `fscache_*_traces` tables feed `__print_symbolic()` output.

## Control flow
Call sites emit cache/volume/cookie reference events as objects are acquired, seen, pinned, invalidated, resized, or released; each tracepoint snapshots IDs, refs/usage counters, flags, auxiliary values, and the symbolic reason.

## Dependencies
- Direct includes: `linux/fscache.h`, `linux/tracepoint.h`, `trace/define_trace.h`
- Includes `linux/fscache.h` for object types and trace enums plus `linux/tracepoint.h`; the final `trace/define_trace.h` instantiates generated trace code.

## Integration points
Used by netfs/cachefiles and FS-Cache core code to correlate cache lifetime, cookie lookup, object access, and invalidation behavior through ftrace/perf.

## Risks
Enum/string tables must remain synchronized with FS-Cache reason values; trace payloads expose internal ref/use counters whose meaning depends on exact call site ordering.

## Test/build signals
Build coverage comes from compiling FS-Cache users with tracepoints enabled; runtime signal is visible under `events/fscache/*` and should show readable reason strings rather than raw numeric values.
