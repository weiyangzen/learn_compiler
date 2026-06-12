# Research: sources/linux/tools/perf/util/auxtrace.h

## Purpose
Defines perf's generic AUX trace contracts for recording, decoding, queueing, mmap handling, indexing, synthesis options, error reporting, and address filtering.

## Important APIs/Data Structures
Important enums are `auxtrace_type`, `itrace_period_type`, and `auxtrace_error_type`. Major structures are `itrace_synth_opts`, `auxtrace`, `auxtrace_record`, `auxtrace_buffer`, `auxtrace_queue`, `auxtrace_queues`, `auxtrace_heap`, `auxtrace_mmap`, `auxtrace_mmap_params`, `auxtrace_index`, `addr_filter`, and `addr_filters`. The header declares all public queue, mmap, record, cache, parse, process, and cleanup functions.

## Control Flow
The header provides inline head/tail accessors for AUX mmap pages. `auxtrace_mmap__read_head()` uses a read barrier after reading `aux_head`; `auxtrace_mmap__write_tail()` uses a memory barrier before publishing `aux_tail`. Other control flow is provided by function pointers in `struct auxtrace` and `struct auxtrace_record`.

## Dependencies
It depends on Linux perf event ABI types, list-compatible consumers, barrier primitives, CPU maps, and perf forward declarations. It avoids full type inclusion for most perf internals by using forward declarations.

## Integration Points
Decoder modules implement `struct auxtrace` callbacks. Recording modules implement `struct auxtrace_record` callbacks. Perf top-level event processing calls the declared wrappers to process auxtrace info, AUX records, errors, flushing, dumping, and cleanup.

## Risks
The structures are shared across many decoder backends, so field semantics must remain stable. Memory-ordering in the inline mmap helpers is critical for correct producer/consumer behavior with the kernel. The `ITRACE_HELP` string must remain consistent with parser behavior in `auxtrace.c`.

## Test/Build Signals
Build signals include successful compilation of all decoder modules against these declarations. Runtime signals include correct dispatch for every `auxtrace_type`, correct ordered decoding through callback pointers, and no stale AUX data after `auxtrace__free()`.
