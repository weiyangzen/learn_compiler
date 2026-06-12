# Research: sources/linux/tools/perf/include/perf/perf_dlfilter.h

## Purpose

`perf_dlfilter.h` defines the public C ABI for perf `--dlfilter` shared objects. It describes sample data, address-location data, helper callbacks supplied by perf, and optional plugin entry points.

## Important APIs/Data Structures

- `PERF_DLFILTER_HAS_MACHINE_PID` indicates that `struct perf_dlfilter_sample` includes `machine_pid` and `vcpu`.
- `PERF_DLFILTER_FLAG_*` values classify branch, call, return, transaction, interrupt, trace, and virtualization sample properties.
- `struct perf_dlfilter_sample` carries sample fields such as `ip`, `pid`, `tid`, `time`, `addr`, ids, period, weight, transaction, IPC counts, CPU, flags, data source, physical address, page sizes, cgroup, cpumode, raw payload, branch stack, raw callchain, event name, machine pid, and vcpu.
- `struct perf_dlfilter_al` describes resolved address-location data, symbol/dso/build-id metadata, filtered state, comm, and private loader data.
- `struct perf_dlfilter_fns` is the function table perf provides: `resolve_ip`, `resolve_addr`, `args`, `resolve_address`, `insn`, `srcline`, `attr`, `object_code`, optional `al_cleanup`, and reserved slots.
- Plugin entry points are `start`, `stop`, `filter_event`, `filter_event_early`, and `filter_description`.

## Control Flow

Perf loads a dlfilter shared object, populates the global `perf_dlfilter_fns` symbol, calls `start()` if present, invokes `filter_event_early()` before internal filtering when implemented, invokes `filter_event()` for sample events, and calls `stop()` at the end. A filter returns 0 to keep a sample, 1 to filter it out, or a negative error code. Plugins can call helper functions during filter callbacks to resolve symbols, retrieve dlarg arguments, inspect attributes, fetch instructions/source lines, and read object code.

## Dependencies

- Includes Linux `perf_event.h` and `types.h`.
- Depends on perf script/dlfilter loader conventions for symbol lookup and function-table initialization.
- Address cleanup semantics depend on loader support for `al_cleanup`.

## Integration Points

- Included by current dlfilter examples such as `dlfilter-show-cycles.c`.
- Older API tests intentionally copy previous versions of this header rather than include it.
- The header is an ABI contract between external dlfilter shared objects and perf, so field order and size compatibility are critical.

## Risks

- Struct fields are append-style compatibility surfaces; reordering or changing types would break existing filters.
- Plugins must check `sample->size` or `al->size` for compatibility before assuming newer fields exist.
- `al_cleanup()` must be checked for NULL before use, as documented.
- Pointer fields refer to perf-owned data with callback-lifetime assumptions; filters should not retain them without copying.

## Test/Build Signals

- Current dlfilters should compile against this header.
- Compatibility tests for v0 and v2 validate that older struct layouts still work with the loader.
- Runtime failures usually surface as dlfilter load errors, negative callback returns, or missing helper data.
