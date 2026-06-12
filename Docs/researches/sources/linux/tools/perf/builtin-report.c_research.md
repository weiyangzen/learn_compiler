# Research: sources/linux/tools/perf/builtin-report.c

## Purpose

`builtin-report.c` implements the `perf report` builtin. It reads a `perf.data` file or pipe, processes recorded events into histograms, resolves samples to machines/threads/maps/symbols, applies sort/filter/callchain/branch/memory/latency options, and displays the result through stdio, TUI, or GTK.

The file also provides alternate report modes for raw/stat counting, task listings, memory-map listings, headers, branch block/cycle summaries, and per-thread read values.

## Important APIs/Data Structures

- `struct report` is the command state. It embeds `struct perf_tool`, `struct perf_session`, event-switching state, UI mode flags, report modes, callchain and memory/branch controls, filters, time ranges, counters, CPU bitmap, branch type stats, and block-report data.
- `cmd_report()` is the public builtin entry. It defines CLI options, reads config, opens `perf_session`, configures `perf_tool` callbacks, prepares sorting/symbol/annotation state, and calls `__cmd_report()`.
- `__cmd_report()` is the processing/display lifecycle. It validates sample type requirements, optionally switches to stats/tasks setup, processes all events, collapses and resorts histograms, creates block reports for total-cycle branch mode, and dispatches to the selected browser/output path.
- `process_sample_event()` is the main sample callback. It applies time/event/CPU/symbol filters, resolves the sample address, selects the histogram iterator mode, accounts annotation/cycle data, updates sample counters, and inserts histogram entries.
- `report__setup_sample_type()` validates whether selected report options are supported by the recorded sample type, including callchains, branch stacks, memory data source, itrace-synthesized callchains/branches, LBR stitching, and DWARF unwind support warnings.
- Histogram output helpers include `report__collapse_hists()`, `report__output_resort()`, `evlist__tty_browse_hists()`, `report__browse_hists()`, and GTK/TUI dispatchers.
- Stats/tasks modes replace the default tool callbacks through `stats_setup()` and `tasks_setup()`.

## Control Flow

`cmd_report()` initializes histogram and annotation options, keeps exited threads available for task/off-CPU reporting, applies `perf_config()` through `report__config()`, and parses the local `options` table. A leftover positional argument is treated as a symbol filter. It then configures disassembler/objdump/addr2line paths, validates annotation and symbol arguments, selects input (`perf.data`, stdin pipe, or `-i`), and enters the `repeat` label used by the browser's data-switch/reload flow.

For each input pass, `cmd_report()` initializes `report.tool` with ordered processing by default and assigns callbacks for samples, mmap/mmap2, comm, namespaces, cgroups, fork/exit, context switches, lost/read/attr/build-id/id-index/AUX/feature events. It creates a `perf_session`, initializes event switching, zstd decompression, ordered-event queue sizing, itrace synth options, and report/session links.

The command then derives branch mode from file header features and user options, handles branch-call and memory modes, selects stdio/TUI/GTK output, forces stdio for header/stats/tasks/thread modes, validates mutually exclusive modes, configures total-cycle branch reports, checks data-type profiling prerequisites, sets up the browser, validates latency/parallelism requirements against recorded switch events and ordered processing, adjusts IPC sort keys, configures sorting/field output, prints headers when requested, initializes annotation/symbol data, parses time ranges, sets traceevent symbol resolution, and calls `__cmd_report()`.

`__cmd_report()` handles SIGINT, applies CPU bitmaps to session and itrace options, initializes per-thread read-value storage, calls `report__setup_sample_type()`, switches to stats/tasks callbacks if requested, and processes events with `perf_session__process_events()`. After processing, it suppresses latency columns for effectively single-threaded profiles unless latency was explicitly preferred, checks memory-load auxiliary data, and either prints stats/tasks output or continues to histogram display.

For normal reports, it warns about restricted kernel pointers, counts histogram entries, optionally dumps verbose session/DSO details or raw trace stats, collapses related histogram entries, recomputes entry counts, errors if there are no samples, resorts output, builds total-cycle block reports when requested, and displays through TUI, GTK, or stdio. If the browser asks to switch/reload data, `cmd_report()` deletes the session, resets callchain state, and repeats.

## Dependencies

This file depends on perf's reader and presentation infrastructure:

- Session/event processing: `util/session.h`, `util/tool.h`, `util/event.h`, `util/evlist.h`, `util/evsel.h`, `util/evswitch.h`, `util/header.h`, `util/data.h`.
- Symbol and address resolution: `util/symbol.h`, `util/map.h`, `util/dso.h`, `util/map_symbol.h`, `util/thread.h`, `util/srcline.h`, `arch/common.h`.
- Histogram/sorting/callchains: `util/hist.h`, `util/sort.h`, `util/callchain.h`, `util/values.h`.
- Specialized modes: `util/mem-info.h`, `util/mem-events.h`, `util/branch.h`, `util/block-info.h`, `util/auxtrace.h`, `util/time-utils.h`.
- UI and diagnostics: `ui/ui.h`, `ui/progress.h`, color/config/debug helpers, dynamic GTK lookup through `dlfcn.h`.
- Optional trace formatting: `HAVE_LIBTRACEEVENT` uses `event-parse.h` and installs a kernel address resolver.
- Linux support libraries: list/rbtree/bitmap/list_sort/string/time helpers, regex, stat, mmap protection flags.

## Integration Points

`perf report` consumes the file contract produced by `perf record`: event attrs, sample IDs, headers/features, build IDs, mmap/comm/fork/exit/namespaces/cgroup records, context-switch records for latency, branch-stack feature flags, AUX trace metadata, compression records, and feature-header events. `process_attr()` updates callchain setup after attr records, which is especially important for pipe mode.

The `perf_tool` callback table is the main integration surface with the generic session reader. Normal mode uses callbacks that update machine/thread/map state and insert samples into hists. Stats mode swaps callbacks to count samples/lost samples. Tasks mode swaps callbacks to reconstruct task trees and optionally maps.

Sorting and histogram output are delegated to global perf sort/hpp infrastructure. `setup_sorting()`, `perf_hpp_list`, `hists__collapse_resort()`, `evsel__output_resort_cb()`, and `hists__fprintf()` determine the final table shape. Branch, memory, hierarchy, IPC, data-type, and total-cycle modes change sort mode, callbacks, annotation needs, and output columns.

UI integration is late-bound by `use_browser`. Stdio prints directly with `evlist__tty_browse_hists()`, TUI uses `evlist__tui_browse_hists()` or block-hist browsing, and GTK resolves `evlist__gtk_browse_hists` from `perf_gtk_handle`. Browser return keys can trigger data switching or reload.

Itrace and time-range integration crosses sample-type setup and event processing. Itrace options can synthesize callchains or last-branch stacks, alter max stack depth, and receive CPU/time filters from report options.

## Risks

- Report options are tightly coupled to recorded sample types. `--sort parent`, callgraph display, `--branch-stack`, `--mem-mode`, LBR stitching, latency/parallelism, data-type profiling, and total-cycle mode all require specific record-time data.
- Pipe mode lacks some header information up front, so sample type and hpp setup have special handling. Changes that assume complete file headers can break pipe input.
- Global configuration is mutated in many branches: `symbol_conf`, `callchain_param`, `sort__mode`, `sort_order`, `field_order`, `use_browser`, annotation options, and filter globals. Browser reload/data-switch paths must reset enough state before `goto repeat`.
- Latency and parallelism depend on ordered events and recorded context-switch events. `--disable-order` or missing `perf record --latency` must continue to reject explicit latency/parallelism requests.
- Branch and memory modes are mutually exclusive and adjust callchain accumulation. Combining branch-call mode, synthesized itrace branches, IPC sort keys, and total-cycle block reports is fragile.
- Task-tree printing recursively follows parent thread relationships. Missing parent threads are handled with errors and fallback ordering, but changes to thread retention can degrade `--tasks`/`--mmaps`.
- Annotation initialization is conditional for performance and memory use. Features such as TUI annotation, symbol IPC, data-type profiling, and total-cycle mode require annotation state before symbol initialization.
- `cmd_report()` returns `0` after normal `__cmd_report()` completion even if `__cmd_report()` returns a non-switch/non-reload value. Error paths before and inside setup still return failures, so changes should preserve intended browser return-key semantics.

## Test/Build Signals

Build coverage should include baseline perf tools plus optional combinations for slang TUI, GTK2, libtraceevent, libdw/libunwind, zstd decompression, and data-type profiling. `#ifdef` sections affect option availability, output browsing, trace formatting, and warnings.

Runtime smoke tests should include `perf report -i perf.data --stdio`, `perf report --header-only`, `perf report --stats`, `perf report --tasks`, `perf report --mmaps`, and raw dump mode. Generated data should include simple samples, callchains from `perf record -g`, branch stacks from branch recording, memory samples from `perf record -d` or equivalent, and latency data from `perf record --latency`.

Negative checks should verify that report rejects callgraph/parent sorting without callchain data, `--branch-stack` without branch data, `--mem-mode` without data source samples, latency/parallelism requests without recorded switch events or with `--disable-order`, and data-type profiling when DWARF support is unavailable.

Output-focused signals include stable histogram collapse/resort behavior, skipped empty events when `--skip-empty` is active, correct group handling with `--group` and `--group-sort-idx`, CPU/time/event-switch filtering, lost-sample accounting in stats mode, branch type stats in branch mode, and browser reload/data-switch not leaking session or stale callchain state.
