# Research: sources/linux/tools/perf/util/session.c

## Purpose

This file implements the core `perf_session` lifecycle and event-processing engine for perf data. It opens and validates perf data headers, creates kernel and guest machine maps, reads events from regular files, pipes, compressed streams, and directory-mode perf data, performs endian conversion, handles ordered-event queuing, dispatches events to `perf_tool` callbacks, reports processing warnings, and exposes helper APIs for session inspection.

## Important APIs/Data Structures

- `__perf_session__new()` creates and initializes a session around `struct perf_data`, `struct perf_tool`, and optional host environment state.
- `perf_session__delete()` releases auxtrace state, kernel maps, decompressed events, environments, machines, evlists, traceevent state, and perf data handles.
- `perf_session__process_events()` is the public event-processing entry point and selects pipe, directory, or regular-file processing.
- `perf_session__deliver_event()` parses a sample, gives auxtrace first chance to consume it, then dispatches through `machines__deliver_event()`.
- `perf_session__process_user_event()` handles non-kernel/user perf record types such as header attrs, tracing data, build IDs, AUXTRACE, ID_INDEX, stat records, compressed records, and feature records.
- `perf_event__swap_ops[]` maps event types to endian-swap functions; `perf_event__attr_swap()` and `perf_event_header__bswap()` are exported helpers.
- `struct reader` is the internal mmap-based regular/directory data reader with per-reader zstd/decompression state.
- `struct deferred_event` stores copied sample events while waiting for matching deferred callchain records.
- Public helpers include `perf_session__peek_event()`, `perf_session__peek_events()`, `perf_session__queue_event()`, `perf_session__deliver_synth_event()`, `perf_session__cpu_bitmap()`, `perf_session__fprintf*()`, `perf_session__env()`, and `perf_session__e_machine()`.

## Control Flow

Session creation initializes machines, ordered events, compression/decompression holders, perf environment data, and optionally opens a perf data file. Read-mode sessions parse the header through `perf_session__open()`, validate `sample_type`, `sample_id_all`, and read format for normal files, set ID header size and `comm_exec`, initialize trace-event raw sample support, open directory data if needed, and set kallsyms defaults. Write/live-style sessions create kernel maps immediately.

Regular-file processing uses `__perf_session__process_events()`. A `reader` mmaps the data area, fetches events with `fetch_mmaped_event()`, processes each event with `perf_session__process_event()`, advances offsets including any skip size, processes decompressed events, and updates progress. Pipe processing reads headers and payloads sequentially into a resizable buffer. Directory processing creates one reader for the main data file and one for each non-empty directory file, then processes bounded chunks from each reader in rotation.

`perf_session__process_event()` endian-swaps the event if needed, validates new/unknown header types, increments event statistics, sends user record types to `perf_session__process_user_event()`, queues timestamped events if ordered processing is enabled, and otherwise calls `perf_session__deliver_event()`.

Delivery parses samples via `evlist__parse_sample()`, allows auxtrace to process or consume the event, resolves the machine by CPU mode/guest state, dumps debug output if requested, and switches on record type. Samples are delivered through `evlist__deliver_sample()`, which handles `PERF_SAMPLE_READ` splitting for grouped counters. MMAP, COMM, FORK, EXIT, LOST, AUX, SWITCH, BPF, text poke, and other events are forwarded to the matching `perf_tool` callback.

After each processing mode, the session flushes ordered events, deferred samples, auxtrace events, and thread stacks, then emits warnings unless disabled.

## Dependencies

This file is a hub for perf utility modules: `evlist`, `evsel`, `machine`, `thread`, `map`, `symbol`, `auxtrace`, `thread-stack`, `sample-raw`, `stat`, `tsc`, `ui/progress`, `perf_data`, compression, architecture helpers, and Linux perf event ABI structures. It depends on mmap/read/lseek system calls, byte-swap helpers, zstd compression wrappers, sysfs reads for warning text, and callback contracts defined by `struct perf_tool`.

## Integration Points

- `perf_session` owns the relationship between perf data files, event selectors, machines, environment metadata, auxtrace decoders, and tool callbacks.
- `perf report`, `perf script`, `perf inject`, and related tools use this layer to turn raw perf records into higher-level callback invocations.
- Ordered event processing integrates through `ordered_events__queue()` and `ordered_events__flush()`.
- AUX trace integration occurs both before normal delivery and during final flush/free paths.
- ID index processing creates guest machines, stores per-ID CPU/TID/machine/vCPU data, and can switch global guest-mode behavior on.
- Public dump/print helpers expose session machine/DSO/event statistics to reporting commands.

## Risks

- Event size and offset validation is critical; malformed or fuzzed perf data can otherwise drive invalid mmap reads or bad skip calculations. The reader has explicit checks but many downstream handlers assume well-formed payloads.
- Endian conversion is broad and record-specific; missing a new event type or field can silently corrupt cross-endian reads.
- Ordered-event fallback depends on timestamp availability; files without `sample_id_all` can force unordered processing for tools that wanted ordering.
- Deferred callchain handling copies events into an evlist list and must flush them on completion to avoid lost samples and leaks.
- Directory-mode processing assumes version 1 directory data whose per-CPU files are already sorted by the kernel.
- Some paths use global state (`perf_guest`, `session_done`, `symbol_conf`) that can affect behavior outside the local session object.
- `perf_session__warn_about_errors()` computes a drop rate using sample counts; callers should ensure stats are meaningful to avoid misleading warnings.

## Test/Build Signals

- Compile coverage should include normal, pipe, compressed, directory, auxtrace, and cross-endian code paths.
- Runtime smoke signals include successful `perf_session__process_events()` on a regular perf.data file, on piped input, and on directory-mode data.
- Cross-endian tests should cover sample records, attrs, mmap/mmap2, CPU/thread maps, stat records, AUXTRACE records, and newer record types.
- Ordered-event tests should verify timestamp queueing, `FINISHED_ROUND` flushing, final flushing, and fallback when `sample_id_all` is absent.
- Guest/virtualization tests should cover `PERF_RECORD_ID_INDEX` with machine/vCPU extension data.
- Error-path tests should exercise unknown event IDs, lost samples, invalid callchains, AUX loss/partial/collision warnings, bad CPU filters, and deferred callchain flushing.
