# Research: sources/linux/kernel/trace/trace_remote.c

## Purpose
`trace_remote.c` implements tracefs support for external trace producers such as firmware or hypervisors that write events into ring-buffer-compatible memory. The kernel registers a named remote, loads/unloads its buffer through callbacks, reads and prints events, and exposes remote event controls under tracefs.

## Important APIs/Data Structures
- `struct trace_remote` stores callbacks, private data, a remote trace buffer, tracefs/eventfs nodes, event metadata, reader locks, buffer size, polling interval, and tracing state.
- `struct trace_remote_iterator` tracks consuming or non-consuming reads, per-CPU ring-buffer iterators, current event, timestamp, lost-event count, and a `trace_seq`.
- Public APIs are `trace_remote_register()`, `trace_remote_alloc_buffer()`, and `trace_remote_free_buffer()`.
- Event control helpers include `trace_remote_enable_event()`, `remote_event_*_show/write()`, and eventfs callback tables.
- Buffer lifecycle helpers include `trace_remote_load()`, `trace_remote_try_unload()`, `trace_remote_enable_tracing()`, `trace_remote_disable_tracing()`, and `trace_remote_reset()`.

## Control Flow
- Registration allocates a `trace_remote`, creates `remotes/<name>` tracefs files, attaches sorted event metadata, creates an `events/<remote>/<event>` hierarchy, and calls an optional remote init callback.
- Writing `tracing_on` loads the remote buffer if needed and asks the provider to start or stop tracing.
- `trace_pipe` opens a consuming iterator, polls remote pages periodically, waits for events, prints them into `trace_seq`, consumes ring-buffer entries, and copies to userspace.
- `trace` opens a non-consuming iterator over stable ring-buffer iterators and advances through events without consuming them.
- Event lookup uses `bsearch()` over caller-supplied events sorted by id.

## Dependencies
- Depends on `linux/trace_remote.h`, remote ring-buffer APIs, tracefs/eventfs, `trace_seq`, workqueues, rwsems, mutexes, and seq/file operations.
- Relies on provider callbacks for loading/unloading buffers, swapping reader pages, resetting, enabling tracing, and enabling individual events.

## Integration Points
- External remote producers register through `trace_remote_register()` and provide `struct remote_event` descriptors with print callbacks and fields.
- The tracefs ABI mirrors local tracing: `tracing_on`, `buffer_size_kb`, `trace`, `trace_pipe`, per-CPU files, `events/.../enable`, `id`, `format`, and header files.
- `trace_remote_alloc_buffer()` is a convenience allocator for providers implementing `load_trace_buffer()`.

## Risks
- Event arrays must be strictly sorted by id; otherwise lookup and registration fail.
- Reader locking is subtle: all-CPU consuming reads exclude per-CPU readers differently than non-consuming reads.
- Buffer unload is conditional on no readers, tracing disabled, and empty buffer; leaks or premature unloads would break providers.
- The checked-out source shows duplicated-looking text in a couple of locations, making build verification important for this snapshot.
- Provider callbacks run under `remote->lock` in several paths and must avoid lock inversions.

## Test/Build Signals
- Build should validate the remote trace APIs and eventfs callbacks.
- Runtime signals include registering a test remote, toggling `tracing_on`, changing `buffer_size_kb` only while unloaded, reading `trace` and `trace_pipe`, per-CPU reads, event enable toggles, and valid `format` output.
