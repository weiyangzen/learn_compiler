# Research: sources/linux/tools/perf/arch/x86/util/event.c

## Purpose

`event.c` provides an x86-64-only helper for synthesizing mmap events for "extra" kernel maps. These synthetic records let perf tools describe kernel mapping ranges that are not covered by ordinary kernel mmap records.

## Important APIs and Data Structures

The exported function under `#if defined(__x86_64__)` is:

```c
int perf_event__synthesize_extra_kmaps(const struct perf_tool *tool,
				       perf_event__handler_t process,
				       struct machine *machine);
```

It uses `struct perf_event__synthesize_extra_kmaps_cb_args` to pass the tool, event handler, machine, and reusable `union perf_event` buffer into the map iteration callback.

The callback `perf_event__synthesize_extra_kmaps_cb()` checks each `struct map`, extracts its `struct kmap`, fills a `PERF_RECORD_MMAP` event, and dispatches it with `perf_tool__process_synth_event()`.

## Control Flow

`perf_event__synthesize_extra_kmaps()` allocates a mmap-event buffer sized for the event plus `machine->id_hdr_size`, gets kernel maps from the machine, iterates them with `maps__for_each_map()`, frees the buffer, and returns the iteration result.

The callback ignores maps that are not extra kernel maps. For each extra map it computes the aligned record size, clears the buffer, sets host or guest kernel misc flags, copies start/length/page-offset/pid/name fields, and passes the synthetic event to the supplied process callback.

## Dependencies

The file depends on perf event, synthetic event, machine, map/kmap, tool, sample, debug, and allocation helpers. The code is compiled only for `__x86_64__`, reflecting that extra kernel maps are an x86-64 concern in this implementation.

## Integration Points

This helper integrates machine map state with perf's synthetic event stream. Higher-level perf session or record/report code can call it so consumers receive mmap records for extra kernel mappings through the same handler path as other synthetic events.

The event names come from `kmap->name`, and host/guest distinction is derived from `machine__is_host()`.

## Risks

Record sizing is sensitive to `PERF_ALIGN()`, filename length, and `id_hdr_size`. Undersizing the allocation or size field would corrupt the synthetic stream. The helper allocates a fixed base buffer once, so it assumes the allocation is large enough for any produced filename plus ID header.

Only maps identified by `__map__is_extra_kernel_map()` are emitted. If map classification changes, this helper may miss records or synthesize unexpected ones.

## Test/Build Signals

Build success on x86-64 confirms the required map and event APIs are present. Runtime signals include successful synthetic mmap processing for extra kernel maps, correct host versus guest kernel `misc` flags, no allocation failure warning, and downstream tools resolving symbols in extra kernel map ranges.
