# Research: sources/linux/tools/perf/util/cs-etm.c

## Purpose
`cs-etm.c` implements perf's CoreSight ETM/ETE AUX trace decoder integration. It turns AUX trace buffers plus CoreSight metadata into synthesized perf instruction and branch samples, handling timestamped and timeless decoding, per-CPU and per-thread trace layouts, trace-ID mapping, OpenCSD decoder setup, memory callbacks, and auxtrace lifecycle hooks.

## Important APIs/Data Structures
- `struct cs_etm_auxtrace` is the session-level auxtrace object. It embeds `struct auxtrace`, owns `auxtrace_queues`, an `auxtrace_heap`, CoreSight metadata blocks, PMU type, timestamp conversion data, synth options, and mode flags such as `timeless_decoding`, `per_thread_decoding`, and `has_virtual_ts`.
- `struct cs_etm_queue` is a decoded AUX queue with the current `auxtrace_buffer`, OpenCSD decoder, buffer offsets, format state, sink ID, and intlists mapping trace IDs to metadata and trace-ID queues.
- `struct cs_etm_traceid_queue` tracks per trace-channel state: current/previous packets, thread and exception level, packet queue, event buffer, instruction period accounting, and optional last-branch ring buffers.
- Public entry points include `cs_etm__process_auxtrace_info_full()`, `cs_etm__get_cpu()`, `cs_etm__get_pid_fmt()`, `cs_etm__etmq_set_tid_el()`, `cs_etm__etmq_is_timeless()`, `cs_etm__etmq_get_packet_queue()`, `cs_etm__etmq_set_traceid_queue_timestamp()`, `cs_etm__convert_sample_time()`, `cs_etm__reset_last_branch_rb()`, and `cs_etm__last_executed_instr()`.
- Internal helpers cover trace-ID metadata extraction and updates, decoder parameter construction for ETMv3/ETMv4/ETE, AUX fragment queueing, sample synthesis, packet flag classification, memory reads, and cleanup.

## Control Flow
`cs_etm__process_auxtrace_info_full()` parses `PERF_RECORD_AUXTRACE_INFO`, creates per-CPU metadata blocks, initializes auxtrace queues, applies itrace synthesis options, registers auxtrace callbacks on the perf session, emits synthetic event attributes, queues indexed AUX fragments when possible, scans `PERF_RECORD_AUX_OUTPUT_HW_ID` records to map trace IDs, falls back to legacy metadata IDs when no HW-ID records exist, and creates OpenCSD decoders.

At event-processing time, `cs_etm__process_auxtrace_event()` queues raw AUXTRACE events when they were not pre-queued, while `cs_etm__process_event()` tracks thread starts, CPU-wide switches, latest kernel timestamps, and per-thread timeless exit flushing. `cs_etm__flush_events()` then drives decoding.

Timestamped decoding seeds a min-heap with the first CoreSight timestamp from each queue, repeatedly processes the earliest trace-ID queue, decodes until the next timestamp, and pushes that timestamp back into the heap. Timeless decoding walks each queue directly, either through one per-thread aggregate trace-ID queue or all per-CPU trace-ID queues.

Decoded packets move through `cs_etm__process_traceid_queue()`. Range packets can synthesize periodic instruction samples and branch samples; exception packets adjust branch flags; discontinuities flush pending branch state. Memory accesses requested by the decoder are resolved through perf thread maps and DSOs.

## Dependencies
- Perf auxtrace/session infrastructure: `auxtrace`, `session`, `evlist`, `evsel`, `tool`, synthetic events, samples, thread maps, symbols, DSOs, and ordered events.
- CoreSight metadata and HW-ID encodings from Linux headers, plus OpenCSD decoder APIs through `cs-etm-decoder/cs-etm-decoder.h`.
- Time conversion uses `perf_tsc_conversion` and `tsc_to_perf_time()`.
- Build requires CoreSight/OpenCSD support for full decoding; without it, the public header supplies a stub.

## Integration Points
- Registered through `session->auxtrace` callbacks for normal perf event processing.
- Consumes `PERF_RECORD_AUXTRACE_INFO`, `PERF_RECORD_AUXTRACE`, `PERF_RECORD_AUX`, `PERF_RECORD_AUX_OUTPUT_HW_ID`, `PERF_RECORD_ITRACE_START`, `PERF_RECORD_SWITCH_CPU_WIDE`, and `PERF_RECORD_EXIT`.
- Produces synthetic perf sample events via `perf_session__deliver_synth_attr_event()` and `perf_session__deliver_synth_event()`.
- Reads executable bytes through `thread__find_map()`, `map__load()`, and `dso__data_read_offset()` so OpenCSD can decode instruction flow and sample payloads.
- Shares structures and decoder callbacks with `cs-etm.h` and the CoreSight decoder backend.

## Risks
- Trace-ID handling is delicate: newer HW-ID packets, legacy metadata IDs, sink IDs, formatted/unformatted buffers, and per-thread aggregation all have different mapping rules.
- Timestamp interpretation can be inaccurate when virtual timestamps are absent and the user does not force timestamp use.
- Packet flag classification depends on instruction decoding and exception-number conventions; SVC, syscall-return, interrupt, and trace-boundary flags can be misclassified if memory reads fail.
- Per-thread overlapping trace IDs are explicitly unsupported and reported as errors.
- Missing DSOs, missing kernel images, or unavailable `/proc/kcore` degrade decode quality and can suppress memory callbacks needed by OpenCSD.

## Test/Build Signals
- Build with `CORESIGHT=1`/OpenCSD enabled to compile the full decoder path; without that, callers should see the "OpenCSD is not linked in" failure from the stub.
- Perf tests should cover old metadata-only files, files with `PERF_RECORD_AUX_OUTPUT_HW_ID`, formatted and raw CoreSight traces, snapshot mode, per-CPU and per-thread sessions, and timestamped versus timeless decoding.
- Runtime validation signals include successful synthetic branch/instruction samples in `perf report`, useful `dump_trace` packet output, and warnings for missing virtual timestamps or missing DSOs rather than crashes.
