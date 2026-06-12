# Research: sources/linux/drivers/hwtracing/intel_th/msu-sink.c

## Purpose
`msu-sink.c` is an example software sink buffer provider for Intel TH MSU. It demonstrates the `struct msu_buffer` provider interface by allocating DMA-backed multiblock windows and unlocking completed windows.

## Important APIs/data structures
- `struct msu_sink_private` stores the device pointer, an array of tracked `sg_table` pointers, and the number of allocated tables.
- `sink_mbuf` is a `struct msu_buffer` with `assign`, `unassign`, `alloc_window`, `free_window`, and `ready` callbacks.
- `module_intel_th_msu_buffer(sink_mbuf)` registers the buffer provider.

## Control flow
On assignment, the sink allocates private state, reserves up to `MAX_SGTS`, and selects `MSC_MODE_MULTI`. Window allocation creates a scatter-gather table sized to the requested bytes and fills each entry with a coherent DMA page allocated from the parent controller device. Freeing releases each coherent page and the table. When a window is ready, the sink calls `intel_th_msc_window_unlock()` to return it to the MSC rotation.

## Dependencies
It depends on the public Intel TH MSU buffer API from `<linux/intel_th.h>`, DMA coherent allocation, scatterlist helpers, and module infrastructure.

## Integration points
`msu.c` discovers this provider by name through its buffer registry and calls the callbacks when users write the provider name to the MSC `mode` sysfs attribute. The ready path re-enters the MSC driver through `intel_th_msc_window_unlock()`.

## Risks
Allocation failure after a partially populated scatterlist can leave cleanup to higher-level teardown. `MAX_SGTS` caps simultaneous windows. The provider immediately unlocks ready windows, so it does not retain or process trace data itself; it is mainly an example sink.

## Test/build signals
Build requires the MSU buffer registration macro and DMA APIs. Runtime testing should write `sink` into an MSC `mode` attribute, allocate multiblock windows through `nr_pages`, start tracing, and verify windows cycle without `stop_on_full` stalls.
