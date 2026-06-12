# Research: sources/linux/tools/perf/util/top.h

## Purpose
Defines perf_top state for interactive top mode, including embedded perf_tool, evlists, options, counters, display flags, queue state, and terminal size.

## Important APIs/Data Structures
- Primary symbols visible in this file: evlist, evsel, perf_session, perf_top, perf_tool, record_opts, evswitch, hist_entry, winsize, ordered_events, mutex, cond, perf_top__header_snprintf(), perf_top__reset_sample_counters().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
The top command initializes the structure, event callbacks update counters/hists, the UI reads fields, and interval display calls the header/reset helpers.

## Dependencies
- Direct includes observed in the file: "tool.h", "evswitch.h", "annotate.h", "mutex.h", "ordered-events.h", "record.h", <linux/types.h>, <stddef.h>, <stdbool.h>, <sys/ioctl.h>.
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Ties together tool callbacks, evswitch, annotate, record options, ordered events, mutex/cond synchronization, and terminal dimensions.

## Risks
Concurrent queue rotation and UI reads require disciplined locking; counter fields are interval-based and reset after display.

## Test/Build Signals
- Build with and without slang support and exercise stdio/TUI modes with event queue rotation and symbol filtering.
- Review build matrix coverage because this file contains preprocessor-gated paths.
- Observed build gates or weak hooks: HAVE_SLANG_SUPPORT.
