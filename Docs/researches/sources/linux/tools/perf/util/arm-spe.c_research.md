# Research: sources/linux/tools/perf/util/arm-spe.c

## Purpose
Implements perf's Arm Statistical Profiling Extension AUX trace decoder integration. It receives `PERF_RECORD_AUXTRACE_INFO` metadata, queues raw SPE AUX buffers, drives the Arm SPE packet decoder, and synthesizes ordinary perf samples such as memory, cache, TLB, branch, remote-access, and instruction events.

## Important APIs/Data Structures
The central state is `struct arm_spe`, which embeds `struct auxtrace`, owns `auxtrace_queues`, an ordering heap, synthesis options, PMU type, time conversion data, synthetic event ids, and per-CPU SPE metadata. `struct arm_spe_queue` is per AUX queue and tracks the decoder, current buffer, pid/tid/cpu, timestamp, thread, last-branch stack, and sample downsampling counter. Public entry is `arm_spe_process_auxtrace_info()`. Session callbacks are installed through `spe->auxtrace.process_event`, `process_auxtrace_event`, `flush_events`, `free_events`, `free`, and `evsel_is_auxtrace`.

## Control Flow
`arm_spe_process_auxtrace_info()` validates metadata, allocates `struct arm_spe`, configures timestamp conversion and synthesis defaults, emits synthetic attr events, processes any existing AUX index, and attaches callbacks to the session. `arm_spe_process_auxtrace_event()` queues raw AUX buffers. During ordered-event processing, `arm_spe_process_event()` converts perf sample time to TSC, updates queues, processes all decoder queues older than the current event timestamp, and handles context-switch pid/tid tracking when SPE context packets are absent. `arm_spe_run_decoder()` repeatedly synthesizes the previous decoded record, decodes the next record, updates timestamps, and yields when the next record belongs after the current perf event. `arm_spe_flush()` drains remaining queues.

## Dependencies
This file depends on the generic AUX infrastructure (`auxtrace.h`), perf session/event/thread/machine helpers, timestamp conversion (`tsc.h`), synthetic event delivery, and the Arm SPE packet/record decoder headers under `arm-spe-decoder/`. It also uses Arm64 MIDR CPU matching from `cputype.h` to interpret implementation-defined data-source encodings.

## Integration Points
It is selected by `perf_event__process_auxtrace_info()` when the auxtrace type is `PERF_AUXTRACE_ARM_SPE`. It consumes AUX buffers from `auxtrace_queues`, emits samples through `perf_session__deliver_synth_event()`, adds synthetic attr events through `perf_session__deliver_synth_attr_event()`, and maps samples to current threads through `machine__set_current_tid()` and `machine__find_thread()`.

## Risks
Correctness is sensitive to timestamp conversion, ordered-events mode, queue heap ordering, and pid/tid reconstruction. Data-source synthesis is CPU-model dependent; old metadata or per-thread traces on heterogeneous systems can reduce accuracy. Branch-stack support is capped at two entries even if options request more. The decoder intentionally skips malformed SPE records, so bad trace data may reduce samples without aborting.

## Test/Build Signals
Build requires Arm SPE decoder symbols, auxtrace support, perf synthetic-event APIs, and Arm64 CPU ID definitions. Runtime validation signals include successful parsing of `PERF_RECORD_AUXTRACE_INFO`, synthetic events named `l1d-miss`, `memory`, `branch`, etc., absence of the "SPE trace requires ordered events" error, and no final warning about missing Arm SPE CONTEXT packets when context packets are expected.
