# Research: sources/linux/tools/perf/util/tool.c

## Purpose
Initializes perf_tool callback tables with default handlers, optional compressed-data support, and delegate wrappers.

## Important APIs/Data Structures
- Primary symbols visible in this file: perf_session, perf_event, decomp, evlist, perf_sample, evsel, machine, ordered_events, delegate_tool, perf_tool, perf_session__process_compressed_event(), process_event_synth_tracing_data_stub(), process_event_synth_attr_stub(), process_event_synth_event_update_stub(), process_event_sample_stub(), process_event_stub(), process_finished_round_stub(), skipn().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
perf_tool__init fills every event callback with either a real generic processor or an unhandled stub; compressed records are decompressed under zstd builds; delegate_tool__init forwards callbacks to another tool.

## Dependencies
- Direct includes observed in the file: "data.h", "debug.h", "event.h", "header.h", "session.h", "stat.h", "tool.h", "tsc.h", <linux/compiler.h>, <sys/mman.h>, <stddef.h>, <unistd.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
This is the callback dispatch backbone for perf_session event processing, ordered events, auxtrace, stat records, feature records, and compressed perf.data.

## Risks
Forgetting to initialize a callback can drop records silently; compressed stream buffering depends on mmap lifetime and remainder handling.

## Test/Build Signals
- Build with and without Zstd, process perf.data containing all synthetic record types, and test delegate wrappers against a tool with custom callbacks.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_ZSTD_SUPPORT.
