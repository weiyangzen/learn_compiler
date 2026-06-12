# Research: sources/linux/tools/perf/util/session.h

## Purpose

This header defines the public `perf_session` object and the APIs used to create, process, inspect, and tear down perf sessions. A session is the main state carrier while perf tools read a perf.data file or operate on live/event data: it links the file header, machines, evlist, auxtrace state, ordered events, perf data handle, tool callbacks, compression state, and metadata needed by event processing.

## Important APIs/Data Structures

- `struct perf_session` contains the session header, host/guest machines, event list, auxtrace callbacks/options/index, optional libtraceevent state, time conversion data, mmap reader state, ordered events, data/tool pointers, byte counters, zstd state, and decompression state.
- `struct decomp_data` tracks a linked list of decompressed event chunks plus the zstd decompressor owner.
- `struct decomp` describes a decompressed event buffer: next pointer, source file position/path, mmap length, current head offset, buffer size, and flexible event data.
- `__perf_session__new()` is the full constructor; inline `perf_session__new()` supplies default `trace_event_repipe=false` and no host environment.
- Processing/delivery APIs include `perf_session__process_events()`, `perf_session__queue_event()`, `perf_session__deliver_synth_event()`, and `perf_session__deliver_synth_attr_event()`.
- Inspection APIs include `perf_session__peek_event()`, `perf_session__peek_events()`, `perf_session__fprintf*()`, `perf_session__dump_kmaps()`, `perf_session__env()`, and `perf_session__e_machine()`.
- Lookup helpers include `perf_session__find_machine()`, `perf_session__findnew_machine()`, `perf_session__findnew()`, and `perf_session__find_first_evtype()`.
- `session_done` and `session_done()` provide a signal-safe stop flag.

## Control Flow

Users create a session with `perf_session__new()` or `__perf_session__new()`, usually passing a `perf_data` object and a callback table in `perf_tool`. The implementation initializes the header, machine hierarchy, event list, auxtrace/decompression state, and processing policy. Event processing then runs through `perf_session__process_events()` and related delivery helpers declared here. Consumers may also peek at events by file offset, deliver synthesized events directly, or query session metadata and machines. The lifecycle ends with `perf_session__delete()`.

## Dependencies

The header includes perf-internal definitions for trace events, event records, headers, machines, data files, ordered events, compression, kernel helpers, rbtrees, and Linux `perf_event` ABI types. Forward declarations keep some dependencies light for callchain, symbol, thread, auxtrace, and instruction-trace synthesis options.

## Integration Points

- Included by event readers, reporting tools, scripting engines, auxtrace decoders, and code that needs access to machines/evlists tied to a perf.data file.
- `struct perf_tool` callbacks depend on session processing declarations for event delivery.
- The machines hierarchy described in the comment establishes the session-to-machine-to-thread ownership model used by the rest of perf.
- The optional `HAVE_LIBTRACEEVENT` member lets the same session carry libtraceevent state when tracepoint decoding is compiled in.

## Risks

- `struct perf_session` is a large shared state object; changes to field ownership or initialization order can break many tools.
- `active_decomp` points either at session-owned or reader-owned decompression state, so users must restore it correctly after reader processing.
- Inline machine lookup helpers expose mutable machine state and assume `machines` has already been initialized.
- `session_done` is global rather than per-session, so concurrent or nested session processing would share cancellation state.
- Public declarations must remain synchronized with `session.c`; mismatch in callback semantics or structure ownership can create subtle lifetime bugs.

## Test/Build Signals

- Build signals are primarily compile/link coverage across perf tools that include `session.h`.
- ABI-style compile checks should catch missing includes, incomplete forward declarations, and mismatched prototypes.
- Runtime signals come from successful creation, event processing, peeking, synthesized delivery, CPU bitmap filtering, and teardown paths in `session.c`.
