# Research: sources/linux/tools/perf/util/data-convert-bt.c

## Purpose
`data-convert-bt.c` implements `perf data convert --to-ctf` using Babeltrace's CTF writer. It reads a perf.data session, defines CTF event classes and streams, maps perf sample and selected non-sample events into CTF payloads, applies optional time filtering, and writes the converted trace directory.

## Important APIs/Data Structures
- `struct ctf_writer` owns Babeltrace writer objects, stream class, clock, per-CPU streams, common field types, and non-sample event classes.
- `struct ctf_stream` wraps a CTF stream, CPU id, and flush counter.
- `struct convert` embeds `struct perf_tool`, the CTF writer, time range filters, counters, and ordered-events queue size.
- Entry point `bt_convert__perf2ctf()` initializes a perf session and writer, installs perf tool callbacks, processes events, flushes streams, and reports conversion statistics.
- Helpers add generic perf sample fields, tracepoint fields, BPF output payloads, callchain sequences, and comm/fork/exit/mmap/mmap2 event classes.

## Control Flow
`bt_convert__perf2ctf()` creates a read-mode `perf_data`, initializes ordered perf-tool callbacks, reads `convert.queue-size`, opens the perf session, parses optional time ranges, creates the CTF writer and clock, sets environment metadata, creates event classes, allocates per-CPU stream slots, then calls `perf_session__process_events()`.

Sample events go to `process_sample_event()`, which skips filtered timestamps, creates a CTF event from `evsel->priv`, sets the CTF clock to `sample->time`, writes generic fields, tracepoint fields, callchains, and BPF output as applicable, then appends to the CPU stream. Non-sample events are optionally converted when `opts->all` replaces the default perf processing callbacks. Pipe-mode feature and tracing-data callbacks delay event class setup until names and tracepoint formats are known.

## Dependencies
- Babeltrace CTF writer and CTF IR APIs.
- Perf session, evlist/evsel, config, tool callbacks, sample parsing, time filters, header/env, and clockid helpers.
- Optional libtraceevent support for tracepoint field formats.
- Linux utility helpers for allocation, endian setup, printing, and time constants.

## Integration Points
- Declared through `data-convert.h` behind `HAVE_LIBBABELTRACE_SUPPORT`.
- Called by the perf data convert command with `struct perf_data_convert_opts`.
- Consumes perf tool callbacks for sample, attr, feature, tracing data, build-id, namespace, lost, fork, exit, comm, mmap, and mmap2 events.
- Uses `evsel->priv` to attach CTF event-class state during conversion.

## Risks
- The converter does not implement every perf sample field; several sample types are marked TODO and are silently omitted from CTF schema.
- CTF identifier validation and duplicate tracepoint fields require alias rewriting; mistakes can desynchronize field type and value emission.
- Stream indexing assumes CPU IDs fit `env->nr_cpus_avail` or the fallback `MAX_CPUS`.
- Error paths must release Babeltrace reference-counted objects; leaks or stale `evsel->priv` values would affect subsequent session use.
- `--tod` requires clock metadata recorded in the input.

## Test/Build Signals
- Requires `HAVE_LIBBABELTRACE_SUPPORT` and, for tracepoint payloads, libtraceevent.
- Useful tests convert perf.data files with hardware samples, tracepoints, BPF output, callchains, pipe-mode features, and `--all` non-sample events.
- Expected runtime signals are a populated CTF directory, successful stream flushes, and conversion summary counts matching processed/skipped samples.
