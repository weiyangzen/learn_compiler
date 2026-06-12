# Research: sources/linux/tools/perf/builtin-timechart.c

## Purpose

`builtin-timechart.c` implements `perf timechart`, an offline SVG visualizer for scheduler, CPU power-state/frequency, and I/O activity. It also implements `perf timechart record`, which wraps `perf record` with the tracepoints needed to generate the later SVG.

The file reads a `perf.data` session, interprets comm/fork/exit/sample events, reconstructs per-task timelines and per-CPU power timelines, optionally records and renders syscall I/O activity, filters visible processes, and emits the final drawing through `svghelper`.

## Important APIs/Data Structures

- `struct timechart` is the command state. It embeds `struct perf_tool`, owns linked lists of processes, power events, and wake events, tracks CPU count/frequency/time bounds, stores mode flags (`power_only`, `tasks_only`, `io_only`, backtrace, topology, force), and keeps I/O rendering thresholds.
- `struct per_pid` tracks a kernel task ID, parent PID, process lifetime, accumulated runtime/bytes, display decision, and its list/current `struct per_pidcomm`.
- `struct per_pidcomm` tracks an executable name lifetime within a PID, display row, current scheduler state, accumulated runtime/bytes, and linked lists of CPU and I/O samples.
- `struct cpu_sample`, `struct io_sample`, `struct power_event`, and `struct wake_event` are hand-rolled linked-list nodes used to render running/waiting/blocked bars, I/O bars, C/P-state bars, and wakeup arrows.
- `process_sample_event()` dispatches samples through `evsel->handler`, where `perf_session__set_tracepoints_handlers()` has installed tracepoint-specific handlers.
- Scheduler handlers include `process_sample_sched_wakeup()` and `process_sample_sched_switch()`, which call `sched_wakeup()` and `sched_switch()` to update task state and create samples.
- Power handlers include current `power:cpu_idle`/`power:cpu_frequency` processing and optional old power tracepoint handlers under `SUPPORT_OLD_POWER_EVENTS`.
- I/O handlers pair syscall enter/exit tracepoints through `pid_begin_io_sample()` and `pid_end_io_sample()`.
- Rendering is centered on `write_svg_file()`, which chooses visible tasks and calls `draw_io_bars()`, `draw_cpu_usage()`, `draw_process_bars()`, `draw_c_p_states()`, and `draw_wakeups()`.

## Control Flow

`cmd_timechart()` allocates fixed-size per-CPU state arrays, parses top-level options and the optional `record` subcommand, rejects simultaneous power-only and tasks-only modes, and either records data or converts an input file to SVG.

For `perf timechart record`, `timechart__record()` builds a `perf record -a -R -c 1 -o <file>` argv with scheduler and power tracepoints, optionally callchains, and optionally old power tracepoints when modern tracepoints are unavailable. `timechart__io_record()` similarly builds a record argv for disk, network, and poll syscall enter/exit tracepoints and filters out the current perf process.

For SVG generation, `__cmd_timechart()` creates a read-mode `perf_session`, initializes the tool callbacks for comm/fork/exit/sample events, initializes symbols, reads header sections for CPU count and optional topology ordering, verifies trace data, installs tracepoint handlers, processes ordered events, finalizes open P-state intervals, sorts PIDs, and writes the SVG.

During event processing, comm events associate command names with PIDs, fork/exit events establish process lifetimes, scheduler switch/wakeup events transition `per_pidcomm` state and produce `cpu_sample` ranges, power events produce `power_event` ranges, and syscall enter/exit pairs produce `io_sample` ranges. `process_sample_event()` also updates `first_time` and `last_time` from sample timestamps and attaches optional textual backtraces via `cat_backtrace()`.

Before drawing, `write_svg_file()` iteratively lowers runtime or byte thresholds until enough tasks are visible, unless explicit process filters are present. It then opens the SVG with dimensions derived from CPU/task counts and emits either an I/O-focused chart or a scheduler/power chart.

## Dependencies

The file depends on perf session and tracepoint infrastructure: `util/session.h`, `util/tool.h`, `util/evlist.h`, `util/evsel.h`, `util/event.h`, `util/header.h`, `util/parse-events.h`, `util/tracepoint.h`, `util/symbol.h`, `util/thread.h`, and `util/callchain.h`.

Rendering depends on `util/svghelper.h`, including global SVG settings such as `svg_page_width`, `svg_highlight`, and topology helpers. Recording mode directly integrates with `cmd_record()` from the perf record builtin. It also uses libtraceevent field decoding through `evsel__intval()`, `event-parse.h` trace flags, pager/parse-options helpers, and Linux list/rbtree/time allocation helpers.

## Integration Points

`cmd_timechart()` is the exported builtin entry point. Recording mode is not an independent recorder; it constructs an argv and calls `cmd_record()`, so it inherits `perf record` behavior and output format.

Offline processing consumes normal perf sessions through `perf_session__new()`, `perf_session__set_tracepoints_handlers()`, and `perf_session__process_events()`. The installed handler table maps exact tracepoint names to local functions, making tracepoint schema and availability the key integration contract.

Symbol and callchain integration is optional and only used when backtraces were recorded. `cat_backtrace()` resolves sample callchains through `machine__resolve()` and `thread__find_symbol()` into strings stored on sample/wakeup nodes for SVG tooltips or annotations.

The SVG layer is a separate output API. This file computes row selection, coordinates, labels, task states, frequency bounds, and event categories, while `svghelper` owns the actual XML/SVG emission.

## Risks

- CPU state arrays are fixed at `MAX_CPUS` and indexed by tracepoint CPU IDs without dynamic bounds checks in the hot handlers, so recordings with unexpected CPU IDs can corrupt memory.
- The timeline model relies on ordered and complete tracepoints. Lost or filtered scheduler/syscall events can leave tasks in stale states, unmatched I/O samples, or inaccurate runtimes.
- `pid_end_io_sample()` assumes the latest open sample is the matching operation. Nested, reordered, partially captured, or cross-thread syscall traces are handled by warnings and skips, but can still distort I/O charts.
- Many nodes are allocated and intentionally retained until process exit; very large traces can consume significant memory because per-sample linked lists are not streamed.
- Tracepoint names and fields are hard-coded. Kernel schema changes to fields such as `state`, `cpu_id`, `prev_pid`, `next_pid`, `prev_state`, `ret`, or `fd` would break parsing.
- Backtrace strings are allocated through `open_memstream()` and attached to events, increasing memory pressure when `-g` is used.
- P-state finalization creates a final event for every CPU up to `numcpus`; inconsistent header CPU counts or missing frequency data can produce placeholder frequency bars.
- The process filter compares names with `strcmp(filt->name, c->comm)` and assumes `c->comm` is valid; incomplete comm data may be fragile around filtered rendering.

## Test/Build Signals

Build signals include successful compilation with and without `LACKS_OPEN_MEMSTREAM_PROTOTYPE`; tracepoint and libtraceevent support must provide the decoded fields used by the handlers.

Runtime smoke tests should cover `perf timechart record -- sleep 1` followed by `perf timechart -i perf.data -o output.svg`, power-only `-P`, tasks-only `-T`, topology sorting, process filtering by PID/name, and callchain capture with `record -g`.

I/O mode should be tested with `perf timechart record -I -- <workload>` and SVG generation using disk, network, sync, and poll activity. Negative or edge checks should include missing tracepoints, old power tracepoint fallback, `-P` plus `-T` rejection, invalid highlight combinations, lost events, and `--io-skip-eagain`, `--io-min-time`, and `--io-merge-dist` rendering behavior.
