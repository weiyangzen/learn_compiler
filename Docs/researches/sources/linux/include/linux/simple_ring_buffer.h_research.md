# Research: sources/linux/include/linux/simple_ring_buffer.h

## Purpose
`simple_ring_buffer.h` declares a lightweight per-CPU ring buffer interface built on ring-buffer page metadata. It exposes enough structure layout for callers to allocate storage while keeping operations in implementation files.

## Important APIs/data structures
- `struct simple_buffer_page` links a buffer page, underlying `buffer_data_page`, entry count, write offset, and page ID.
- `struct simple_rb_per_cpu` tracks tail, reader, and head pages; the allocated page array; metadata; page count; status; overrun and timestamp state; and callbacks.
- Status values are `SIMPLE_RB_UNAVAILABLE`, `SIMPLE_RB_READY`, and `SIMPLE_RB_WRITING`.
- APIs include `simple_ring_buffer_init()`, `simple_ring_buffer_unload()`, `simple_ring_buffer_reserve()`, `simple_ring_buffer_commit()`, tracing enable/disable, reset, reader-page swap, and MM-specific init/unload helpers.

## Control flow
A caller allocates `simple_rb_per_cpu` and page descriptors, initializes them with a `ring_buffer_desc`, reserves space with a timestamp, writes event data into the returned pointer, and commits it. Readers can swap the reader page. Tracing can be enabled or disabled, and reset/unload paths release or reinitialize buffer state. MM-specific helpers allow custom load/unload callbacks for page virtual addresses.

## Dependencies
The header includes list, ring buffer, ring buffer types, and generic types. It references `struct ring_buffer_desc`, `struct trace_buffer_meta`, `struct simple_rb_cbs`, and `struct buffer_data_page` from ring-buffer headers.

## Integration points
This interface integrates tracing-style per-CPU buffer storage with users that need a simpler ring buffer abstraction. MM helpers connect the buffer to custom page mapping or loading mechanisms.

## Risks
The header exposes internal allocation-size structures, so layout changes affect callers. Reserve/commit sequencing must be correct; a missing commit can leave status as writing or lose data. Status transitions and reader-page swaps require implementation-side synchronization discipline not visible here. Overrun tracking and timestamps are per-CPU state.

## Test/build signals
Build signals include users that allocate `simple_buffer_page` arrays and include ring-buffer types. Runtime tests should cover initialization, reserve/commit cycles, tracing disable behavior, reset, reader-page swapping, overrun accounting, unload cleanup, and MM load/unload callback paths.
