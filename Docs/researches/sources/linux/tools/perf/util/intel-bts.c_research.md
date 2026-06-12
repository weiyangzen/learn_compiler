# Research: sources/linux/tools/perf/util/intel-bts.c

## Purpose
`intel-bts.c` implements decoding and synthesis for Intel Branch Trace Store auxtrace data in perf. It turns raw BTS branch records into synthesized perf branch samples, integrates with ordered auxtrace queues, handles snapshot overlap, and emits error events for lost trace or missing instruction bytes.

## Important APIs/Data Structures
`struct intel_bts` owns the auxtrace callbacks, queues, heap, session, host machine, PMU metadata, TSC conversion, synthesis options, branch sample metadata, and event counters. `struct intel_bts_queue` stores per-queue state including current buffer, pid/tid/cpu, heap membership, timestamp, decoded instruction, and sample flags. `struct branch` models one BTS record with little-endian `from`, `to`, and `misc` fields.

The main exported function is `intel_bts_process_auxtrace_info()`. Internal APIs include queue setup, heap processing, overlap fixing, branch classification with `intel_pt_get_insn()`, synthesized sample delivery, auxtrace event ingestion, flush/free callbacks, and synthesized event creation.

## Control Flow
`intel_bts_process_auxtrace_info()` validates metadata, allocates `struct intel_bts`, initializes queues, installs auxtrace callbacks on the session, copies synthesis options, creates synthetic branch event attributes when requested, and processes any auxtrace index.

During session processing, `intel_bts_process_event()` requires ordered events, updates queues, converts event time to TSC, drains buffers whose references are due, flushes a tid's queue on exit, and reports truncated AUX data as lost trace when error synthesis is enabled. `intel_bts_process_auxtrace_event()` queues raw AUXTRACE data for non-sampling mode. `intel_bts_flush()` drains all remaining queued trace.

Per buffer, `intel_bts_process_buffer()` walks fixed-size branch records, skips empty records, decodes the source instruction to classify calls, returns, syscalls, interrupts, or trace begin/end, updates thread-stack state if requested, applies branch filters, and delivers synthesized samples.

## Dependencies
This implementation depends on perf auxtrace queues/heaps, session delivery, evsel/evlist metadata, machine/thread memory lookup, thread-stack synthesis, TSC conversion, endian helpers, zalloc, and the Intel PT instruction decoder. It assumes BTS records are little-endian and fixed at three 64-bit fields.

## Integration Points
The file plugs into `struct auxtrace` callbacks: process regular events, process auxtrace events, flush, free events, free the decoder, and detect auxtrace evsels. It integrates with perf's synthetic event path, `itrace_synth_opts`, thread stack reconstruction, and branch sample injection.

## Risks
Ordered events are mandatory; unordered tools fail. Split buffers are rejected. Snapshot overlap trimming is byte-comparison based and must preserve record alignment. Instruction lookup can fail if thread memory is unavailable, changing branch classification or producing errors. Endian conversion and fixed branch size assumptions are critical for cross-host decoding.

## Test/Build Signals
Build coverage needs Intel BTS and auxtrace enabled. Runtime signals include successful `perf report`/`perf script` decoding of `intel_bts` data, synthesized branch samples with expected IDs and flags, lost-trace errors for truncated AUX records, correct snapshot overlap behavior, and clean flushing on `PERF_RECORD_EXIT`.
