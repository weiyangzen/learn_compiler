# Research: sources/linux/kernel/trace/remote_test.c

## Purpose
`remote_test.c` implements a simple trace-remote test module backed by `simple_ring_buffer`. It allocates per-CPU simple ring buffers from a remote trace buffer descriptor, exposes a tracefs `write_event` file, and validates the remote-event path by writing a small selftest event into the current CPU's remote buffer.

## Important APIs/Data Structures
- `DEFINE_PER_CPU(struct simple_rb_per_cpu *, simple_rbs)` stores one simple ring buffer handle per CPU.
- `remote_test_buffer_desc` tracks the active `trace_buffer_desc` allocated through trace-remote.
- `simple_rbs_lock` serializes write-side access against load and unload.
- `remote_test_load_simple_rb()` and `remote_test_unload_simple_rb()` allocate, initialize, unload, and free per-CPU simple ring buffers.
- `remote_test_load()` and `remote_test_unload()` are the trace-remote lifecycle callbacks for allocating and freeing the full descriptor.
- `remote_test_enable_tracing()`, `remote_test_swap_reader_page()`, `remote_test_reset()`, and `remote_test_enable_event()` provide control callbacks used by the remote tracing core.
- `write_event_write()` reserves and commits `struct remote_event_format_selftest` records.

## Control Flow
When loaded by the trace-remote framework, `remote_test_load()` sizes and allocates a `trace_buffer_desc`, asks `trace_remote_alloc_buffer()` to populate it for all possible CPUs, then iterates each ring-buffer descriptor to initialize a matching `simple_ring_buffer`. If any CPU fails, it unloads already-created simple buffers, frees the remote descriptor, and returns an error pointer.

The tracefs initializer creates `write_event`. A user write parses an unsigned integer, takes `simple_rbs_lock`, verifies the generated `remote_event_selftest` is enabled, disables preemption, fetches the current CPU's simple ring buffer, reserves an event with `trace_clock_global()`, fills the remote event ID and payload, then commits it.

Unload checks the descriptor identity, unloads each per-CPU simple ring buffer, clears `remote_test_buffer_desc`, frees trace-remote resources, and releases the descriptor memory.

## Dependencies
- `linux/trace_remote.h` for remote buffer descriptors and callback contracts.
- `linux/simple_ring_buffer.h` for the actual per-CPU backing buffer operations.
- `linux/tracefs.h` for creating the `write_event` file.
- Generated remote event support from `trace/define_remote_events.h` and the local `remote_test_events.h`.
- Kernel allocation, percpu, mutex, preemption, user parsing, and trace clock helpers.

## Integration Points
- The `REMOTE_EVENT_INCLUDE_FILE` macro points event generation at `kernel/trace/remote_test_events.h`.
- Trace-remote calls the load/unload/control callbacks to mediate buffer ownership and reader-page swapping.
- `write_event` provides a user-triggered producer path for the remote selftest event.
- The simple ring buffer's reader-page swap and reset operations are surfaced through trace-remote callbacks.

## Risks
- The file notes that `remote_event_selftest.enabled` is used directly and is racy, acceptable only for a simple test module.
- `write_event_write()` races with load/unload unless `simple_rbs_lock` is held; any future producer path must take the same lock.
- CPU IDs are checked against `NR_CPUS`, but unavailable or uninitialized per-CPU buffers still return `-EINVAL`/`-ENODEV`.
- `remote_test_load()` assumes a single active descriptor and rejects a second load with `-EINVAL`.

## Test/Build Signals
- Build requires remote event generation, trace-remote, tracefs, and simple ring buffer support.
- Successful initialization should create the tracefs `write_event` control and allow trace-remote to allocate buffers.
- Writing a number to `write_event` should commit a selftest event only after the event has been enabled.
- Error paths are visible through `WARN_ON()` when duplicate descriptors, mismatched unloads, or simple ring buffer operations fail.
