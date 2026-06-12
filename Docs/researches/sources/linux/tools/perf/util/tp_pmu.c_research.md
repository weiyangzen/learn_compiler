# Research: sources/linux/tools/perf/util/tp_pmu.c

## Purpose
Implements tracepoint PMU enumeration, ID lookup, event metadata formatting, counting, and existence checks.

## Important APIs/Data Structures
- Primary symbols visible in this file: io_dirent64, io_dir, for_each_event_args, pmu_event_info, tp_pmu__id(), tp_pmu__for_each_tp_event(), tp_pmu__for_each_tp_sys(), perf_pmu__is_tracepoint(), for_each_event_cb(), for_each_event_sys_cb(), tp_pmu__for_each_event(), num_events_cb(), num_events_sys_cb(), tp_pmu__num_events(), tp_pmu__have_event().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
It walks tracing/events systems and event directories, reads id and format files, builds pmu_event_info records, and invokes caller callbacks.

## Dependencies
- Direct includes observed in the file: "tp_pmu.h", "pmus.h", <api/fs/fs.h>, <api/fs/tracing_path.h>, <api/io_dir.h>, <linux/kernel.h>, <errno.h>, <string.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by PMU listing/printing code and tracepoint event parsing to expose tracepoints as PMU events.

## Risks
Tracingfs/debugfs availability, directory races, permission failures, and large format files can affect discovery; event names require system:event syntax.

## Test/Build Signals
- Run perf list and tracepoint lookup on systems with mounted tracingfs, missing tracingfs, and tracepoints with tabs or unusual format contents.
