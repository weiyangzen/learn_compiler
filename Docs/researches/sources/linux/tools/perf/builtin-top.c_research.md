# Research: sources/linux/tools/perf/builtin-top.c

## Purpose

`builtin-top.c` implements `perf top`, the live profiling command that continuously samples a target, resolves samples to symbols, maintains histograms, and displays an updating table or TUI view. It supports user/kernel filtering, callchains, branch stacks, cgroups, namespaces, sideband BPF metadata, live annotation, overwrite/non-overwrite ring buffers, and interactive stdio controls.

Unlike offline report commands, this file owns the live event loop: opening counters, mmaping ring buffers, draining samples, ordering/dropping delayed events, processing them in a worker thread, and refreshing a UI thread until the user exits or a signal stops collection.

## Important APIs/Data Structures

- `cmd_top()` is the builtin entry. It creates and configures `struct perf_top`, parses options/config, validates symbols and targets, creates default events/maps, initializes sorting/annotation/session state, starts sideband BPF tracking when needed, and calls `__cmd_top()`.
- `struct perf_top` is defined in perf utility headers and used here as the central state object. This file relies on its evlist/session/tool pointers, `record_opts`, display options, sample counters, lost/drop counters, selected event, symbol filter entry, window size, and ordered-event queue fields.
- Display helpers include `perf_top__print_sym_table()`, `perf_top__resort_hists()`, `perf_top__show_details()`, `perf_top__handle_keypress()`, `display_thread()`, and `display_thread_tui()`.
- Annotation helpers include `perf_top__parse_source()`, `perf_top__record_precise_ip()`, `__zero_source_counters()`, and `ui__warn_map_erange()`.
- Sampling and event ingestion are handled by `perf_top__start_counters()`, `perf_top__mmap_read_idx()`, `perf_top__mmap_read()`, `process_thread()`, `deliver_event()`, and `perf_event__process_sample()`.
- Ordered-event queue state is initialized and freed by `init_process_thread()` and `exit_process_thread()`, with `rotate_queues()` swapping double buffers between the mmap reader and processing thread.
- Option parsing hooks include `parse_callchain_opt()`, `callchain_opt()`, `perf_top_config()`, and `parse_percent_limit()`.

## Control Flow

`cmd_top()` initializes histogram and annotation defaults, creates an evlist, reads top-specific config, records host environment command-line and CPU ID data, parses all live profiling options, validates symbol/annotation arguments, and defaults to system-wide profiling when no target is specified. If no events were supplied, it creates default sampling events, initializes event switching, resolves mode conflicts such as hierarchy with fields and LBR stitching without LBR callgraphs, and sets branch/callchain-derived sort behavior.

The command then selects stdio or TUI output, creates an in-memory session, configures sorting and UID filters, creates CPU/thread maps, normalizes record options, initializes symbol/annotation infrastructure, sizes terminal output, decides whether BPF sideband events are needed, and starts the BPF sideband thread if possible.

`__cmd_top()` locates objdump if needed, registers callchain params, registers the idle thread, enables multithreaded mode, initializes the ordered-event double queue, configures namespace/cgroup tool flags, synthesizes existing BPF/cgroup/thread metadata, optionally reads CPU topology for socket sorting, uniquifies evsel names, opens and mmaps counters through `perf_top__start_counters()`, sets sample ID header sizes, and enables events for non-empty targets.

Two threads are created: `process_thread()` waits for queued ordered events and flushes them through `deliver_event()`, while either `display_thread()` or `display_thread_tui()` periodically resorts histograms and refreshes the UI. The main thread performs the live mmap read loop, calling `perf_top__mmap_read()` and polling the evlist when needed. Window resize signals update terminal dimensions for stdio mode.

`perf_top__mmap_read_idx()` reads events from each mmap buffer, extracts timestamps, queues copies into the active ordered-event queue, consumes mmap data, and coordinates queue rotation with the processing thread. `deliver_event()` parses samples, applies event-switch and user/kernel/guest filtering, routes sample events to `perf_event__process_sample()`, updates lost-event accounting, and processes non-sample metadata events into the session machine state.

`perf_event__process_sample()` resolves sample addresses, warns about restricted or missing kernel symbols, inserts entries into hists with either normal or cumulative iterators, accounts cycles/branch data, and records precise-IP annotation samples when a symbol is being shown. UI paths periodically decay, zero, collapse, and output-resort histograms before rendering.

## Dependencies

This file depends on live perf event infrastructure: `util/evlist.h`, `util/evsel.h`, `util/evsel_config.h`, `util/mmap.h`, `util/ordered-events.h`, `util/session.h`, `util/tool.h`, `util/record` options through `util/top.h`, `util/target.h`, and sample parsing in perf core types.

Symbol and presentation dependencies include `util/symbol.h`, `util/dso.h`, `util/map.h`, `util/machine.h`, `util/thread.h`, `util/hist`/`sort` infrastructure, `util/annotate.h`, `util/callchain.h`, branch parsing, UI/browser helpers, terminal helpers, and architecture annotation helpers. Optional integrations include BPF sideband events, cgroup and namespace events, libpfm parsing, slang TUI support, and LBR callgraph stitching.

System dependencies include pthreads, signals, polling, terminal attributes, sched realtime priority, `prctl`, `unshare(CLONE_FS)` for namespace symbol resolution, `uname` for diagnostics, and mmap/perf ring-buffer APIs.

## Integration Points

`cmd_top()` is exported to the perf command dispatcher. It shares record-option parsing/configuration with recording paths but uses those options for live mmap sampling rather than writing `perf.data`.

The evlist/session/machine contract mirrors `perf record` plus `perf report`: evsels are configured/opened/mmaped, events are read from kernel ring buffers, metadata events update machine/thread/map state, and samples are resolved into histogram entries. This lets top reuse report-style sorting, callchain, branch, annotation, and symbol filtering infrastructure.

Display integration splits between stdio and TUI. Stdio mode owns terminal input and printing locally; TUI mode delegates browsing to `evlist__tui_browse_hists()` with a timer callback that resorts new samples. Interactive commands update fields such as delay, entry count, active event, count filter, annotation percent, symbol focus, and user/kernel visibility.

Annotation integration is live. A selected histogram entry can be disassembled with `symbol__annotate()`, then precise sample IPs update per-symbol annotation histograms as new samples arrive.

## Risks

- The command is multithreaded. The main thread, processing thread, and UI thread share counters, histograms, selected symbols, done flags, and queue state; histogram operations rely on per-hists locking in the sample path but display-time state changes remain delicate.
- Ordered-event queue rotation uses a condition variable and a `rotate` flag. Missed signaling or queue ownership mistakes can stall processing or drop live samples.
- `should_drop()` discards samples older than the display delay relative to `last_timestamp`; high load, slow symbol resolution, or long UI pauses can bias live output.
- Overwrite mode must be consistent across all events and can fall back to non-overwrite only when the first event fails due to missing backward-ring-buffer support.
- Live annotation may sleep or warn while handling address-range and memory errors. The code temporarily releases a hists lock before sleeping, so lock ordering must stay consistent.
- Symbol resolution warnings depend on kernel pointer restrictions, vmlinux availability, guest machines, and lazy DSO loading. Changes can easily duplicate warnings or hide important unresolved-sample information.
- Terminal handling in stdio mode manipulates raw-ish input state repeatedly; early exits must restore `termios` state.
- Realtime priority applies to the process after worker creation and can fail due to permissions; that path currently aborts live collection.
- Sideband BPF/cgroup metadata is best-effort; failure degrades annotation of programs created after startup but should not abort profiling.

## Test/Build Signals

Build coverage should include baseline perf tools plus optional slang TUI, libbpf/BPF event support, libpfm, and architecture annotation support. Builds without optional features should still expose stdio profiling.

Runtime smoke tests should cover `perf top --stdio -d 1`, default events with no explicit target, `-p`/`-t` targets, `-a` system-wide mode, `-C` CPU filters, explicit `-e` events, callgraphs with `-g`/`--call-graph`, branch options, UID filters, cgroup selection, and source annotation through `--sym-annotate`.

Interactive/stdout checks should exercise delay changes, entry-count changes, active event switching, count/percent filters, user/kernel hiding, zero/decay toggling, symbol annotation start/stop, and clean quit. Stress checks should cover lost samples, high-frequency sampling, overwrite fallback, missing vmlinux/kptr-restrict warnings, BPF sideband failure, invalid LBR stitching options, and terminal resize handling.
