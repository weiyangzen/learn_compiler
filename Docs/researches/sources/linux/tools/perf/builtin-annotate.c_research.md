# Research: sources/linux/tools/perf/builtin-annotate.c

## Purpose

This file implements `perf annotate`, which reads a perf data file, resolves samples to DSOs and symbols, builds histograms, and displays annotated assembly, source, branch, or data-type information through stdio, TUI, or GTK frontends.

## Important APIs and Data Structures

`struct perf_annotate` owns the command's `struct perf_tool`, session pointer, UI mode flags, filters, branch-stack state, data-type mode, minimum percent, target symbol, CPU filter, and CPU bitmap. The perf tool callbacks process samples, mmap events, comm/fork/exit, namespaces, attrs, build IDs, tracing data, id indexes, auxtrace records, and feature records.

Important helpers include `process_basic_block()` and `process_branch_stack()` for branch-range accounting, `evsel__add_sample()` for histogram insertion and annotation sample accounting, `process_sample_event()` for session sample callbacks, `hists__find_annotations()` for display iteration, and `__cmd_annotate()` for session processing and final sorting.

## Control Flow

`cmd_annotate()` initializes annotation and histogram subsystems, parses many display, symbol, DSO, CPU, source, disassembler, percent, itrace, and data-type options, validates symbol arguments, builds a perf session, configures tool callbacks, initializes symbols, chooses browser mode, sets sort order, and calls `__cmd_annotate()`.

During event processing, `process_sample_event()` resolves each sample to an address location, filters by CPU, and delegates to `evsel__add_sample()`. That helper filters by symbol name if requested, accounts branch-stack coverage, handles branch histograms when needed, otherwise adds a normal hist entry and increments address samples.

After `perf_session__process_events()`, `__cmd_annotate()` collapses and sorts histograms per event, handles event groups, and calls `hists__find_annotations()`. Display then uses data-type annotation, GTK, TUI, stdio, or stdio2 paths depending on options and build support.

## Dependencies

The file depends on perf session, evlist, evsel, hist, sort, symbol, DSO, map, machine, branch, block-range, annotate, annotate-data, auxtrace, parse-events, UI progress, and browser infrastructure. Optional paths depend on slang, GTK, libtraceevent, and libdw support.

## Integration Points

`cmd_annotate()` is the builtin entry for `perf annotate`. It shares global annotation options, symbol configuration, sort configuration, input name, quiet/verbose flags, dump-trace behavior, and browser selection with other perf reporting commands. It consumes perf.data through `perf_session__new()` and callback-driven event processing.

## Risks

The command has many option interactions: data-type mode requires DWARF support, GTK lacks `--show-nr-samples`, branch-stack display changes sort mode, and event grouping delays display. Symbol filtering can delete nonmatching symbols from a DSO's symbol tree, which is efficient but invasive. In non-debug builds, the session is intentionally not deleted on exit to speed large-file shutdown, which can hide leak-style cleanup problems. Annotation quality depends on objdump, addr2line, debug info, symbol resolution, and source path options.

## Test and Build Signals

Build coverage should exercise stdio-only, slang TUI, GTK, libdw, and libtraceevent configurations. Runtime checks include `perf annotate -i perf.data --stdio`, symbol filtering with `--symbol`, CPU filtering with `--cpu`, raw trace dumping, branch-stack data when available, and data-type annotation on builds with DWARF support. Expected signals are successful event processing, nonzero sample histograms, sorted annotation output, or a clear "no samples" error.
