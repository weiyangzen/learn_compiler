# Research: sources/linux/include/trace/events/percpu.h

## Purpose
Defines the `percpu` trace system for percpu allocation, free, allocation failure, chunk creation, and chunk destruction.

## Important APIs/Data Structures
`percpu_alloc_percpu`, `percpu_free_percpu`, `percpu_alloc_percpu_fail`, `percpu_create_chunk`, and `percpu_destroy_chunk` record allocation size/alignment, reserved/populated sizes, atom size, distance, offsets, base addresses, and GFP flags.

## Control Flow
Percpu allocator call sites emit events for successful allocations/frees, failure paths, and chunk lifecycle. The tracepoint snapshots allocator parameters and memory flags for diagnosing fragmentation and allocation policy.

## Dependencies
Includes `linux/tracepoint.h` and `trace/events/mmflags.h`.

## Integration Points
Memory allocator tracing can correlate percpu allocations with module/subsystem behavior and chunk lifecycle under the `percpu` namespace.

## Risks
Base addresses and offsets expose allocator layout. Failure events require correlating GFP flags and sizes with system state. High allocation rates can produce noisy traces.

## Test/Build Signals
Build validates mm flag formatting. Runtime signals are allocation/free traces during boot, module load/unload, or synthetic percpu allocator tests.
