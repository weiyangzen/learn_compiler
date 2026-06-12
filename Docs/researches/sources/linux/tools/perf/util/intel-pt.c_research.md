# Research: sources/linux/tools/perf/util/intel-pt.c

## Purpose
Implements perf's Intel Processor Trace auxtrace decoder glue. It turns AUX trace buffers plus sideband perf records into synthesized branch, instruction, cycle, transaction, PTWRITE, power, event, iflag, and PEBS samples, while preserving time ordering, context switches, guest metadata, and optional trace dumping/logging.

## Important APIs/Data Structures
Core state is `struct intel_pt`, which owns auxtrace queues, heap ordering, PMU metadata from AUXTRACE_INFO, synthesis options, time conversion, filters, VMCS TSC-offset data, and synthesized event IDs. `struct intel_pt_queue` is the per-queue decoder context: buffer cursor, decoder state, thread/guest identity, timestamps, branch/callchain scratch storage, PEBS event bindings, and switch-state tracking. Important entry points are `intel_pt_process_auxtrace_info()`, `intel_pt_process_event()`, `intel_pt_process_auxtrace_event()`, `intel_pt_queue_data()`, `intel_pt_flush()`, and `intel_pt_free()`; synthesis helpers include `intel_pt_synth_events()`, `intel_pt_sample()`, and the per-sample emitters.

## Control Flow
Initialization parses AUXTRACE_INFO, configures time conversion and decode mode, installs `session->auxtrace` callbacks, synthesizes event attributes, queues AUX data, and optionally configures time ranges or VM time correlation. Runtime event processing converts perf time to TSC, updates queues, drains decoder queues before the current timestamp, augments regular samples with callchains/last-branch stacks, and consumes sideband records such as AUX, ITRACE_START, AUX_OUTPUT_HW_ID, SWITCH, sched_switch, and TEXT_POKE. Queue processing uses an auxtrace heap for timestamp order; each queue repeatedly decodes Intel PT packets, emits requested synthetic samples, handles decoder errors, and updates thread-stack state. Final flush drains all remaining queues and cleanup releases auxtrace buffers, decoder queues, thread references, filters, and scratch buffers.

## Dependencies
Depends heavily on perf session, evlist/evsel, machine/thread/map/dso/symbol, thread-stack, auxtrace queue/heap, synthetic event, time conversion, addr-filter, and Intel PT decoder libraries. It also uses x86 perf register definitions, libtraceevent-gated sched_switch handling, Linux rbtree/list helpers, and config parsing.

## Integration Points
Registered as the Intel PT auxtrace implementation through callbacks stored in `struct auxtrace`. It integrates with `perf report`, `perf script`, and `perf inject` by delivering synthesized sample and error events through `perf_session__deliver_synth_event()`. It cooperates with sideband events for process/thread identity, text poke cache invalidation, guest code correlation, context switch synchronization, and PEBS-via-PT sample reconstruction.

## Risks
The file is sensitive to timestamp conversion, ordered event delivery, buffer overlap repair, and decoder state transitions. Missing sched_switch/context-switch sideband records can make per-CPU tracing attribution wrong. VM time correlation requires MTC and rejects timeless decoding or explicit time ranges. PEBS reconstruction depends on applicable-counter metadata and data-source format detection. Memory ownership is broad, so error paths must keep auxtrace queues, scratch samples, thread refs, and filter strings balanced.

## Test/Build Signals
Build signals include availability of the Intel PT decoder objects and perf auxtrace support; sched_switch handling changes with `HAVE_LIBTRACEEVENT`. Runtime signals are `perf record -e intel_pt// ...` followed by `perf report/script/inject --itrace`, AUXTRACE_INFO parsing, synthesized event attr delivery, and warnings for pipe mode, missing sideband events, or decoder auxtrace errors. Useful tests exercise timeless and timestamped decoding, snapshot/sampling AUX, time ranges, branch/callchain synthesis, text-poke invalidation, and PEBS-via-PT events.
