# Research: sources/linux/tools/perf/util/hist.c

## Purpose

`hist.c` implements perf histogram aggregation, sorting, collapsing, filtering, pairing, statistics, and lifecycle management. It is the core implementation behind perf report/top histogram entries and their output ordering.

## Important APIs/Data Structures

Exported APIs include column width helpers, entry add paths (`hists__add_entry()`, `hists__add_entry_ops()`, `hists__add_entry_block()`), iterator ingestion via `hist_entry_iter__add()`, entry deletion, collapse/output resort functions, filter functions, event/sample counters, pairing functions for diff-style comparison, cycle accounting, title/stat formatting, config parsing, and `hists__init()`.

The main data structures come from `hist.h`: `struct hists` owns input/collapsed/output rbtrees, stats, filters, column widths, mem-stat data, and output format lists; `struct hist_entry` owns the aggregated sample key and counters; `struct he_stat` stores period/latency/weight/sample counters; and `struct hist_iter_ops` abstracts normal, branch, memory, and cumulative callchain iteration.

## Control Flow

Sample ingestion builds a template entry from address, sample, branch, memory, block, and KVM data, then `hists__findnew_entry()` either merges it into an existing rbtree node or allocates a new `hist_entry`. Iterator mode first resolves callchains, adds the self entry, then walks parent/branch/memory/cumulative entries through the selected `hist_iter_ops`.

Resort flow separates input, collapsed, and output trees. Collapse compares entries with each sort format's collapse callback, then output resort uses sort callbacks and applies filters, hierarchy handling, and optional progress callbacks. Filtering either walks flat output entries or hierarchy entries, marks filter bits, recomputes non-filtered stats, recalculates widths, and may resort hierarchy output because child filters affect parent periods.

Lifecycle flow is explicit: entries clone referenced thread/map/branch/memory/raw/sample data on creation and release them in `hist_entry__delete()`. `hists_evsel__init()` attaches `struct hists` to each evsel via `evsel__object_config()`, and `hists_evsel__exit()` deletes trees and per-hist output format copies.

## Dependencies

This file depends heavily on perf symbol, map, thread, branch, mem-info, block-info, KVM, callchain, annotate, srcline, sort, units, evlist/evsel, cgroup, namespace, and UI progress modules. It uses Linux rbtree helpers, zalloc/string/time helpers, `symbol_conf` global reporting configuration, and math/errno/inttypes from libc.

## Integration Points

Perf report/top call these routines to aggregate samples into evsel-local histograms and later render them through hpp formatting code. Sort keys and output columns are supplied by the perf hpp/sort infrastructure. Diff mode uses `hists__match()`, `hists__link()`, and `hists__unlink()` to pair entries across hist sets. Callchain and branch-cycle accounting integrate with annotation and IPC reporting.

## Risks

The implementation is stateful and pointer-heavy: entries participate in multiple rbtrees and pair lists, so incorrect deletion or resort ordering can corrupt trees. Filtering relies on bit masks and global `symbol_conf`, making behavior dependent on report mode. Hierarchy mode has separate tree traversal and period propagation rules. Entry comparison callbacks must remain consistent across lookup, collapse, and sort paths, or aggregation will split/merge incorrectly. Many fields are optional clones, so ownership changes in referenced modules can introduce leaks or double frees.

## Test/Build Signals

Build signals include successful compilation with all sort/hpp/callchain dependencies. Runtime signals include stable `perf report` aggregation, correct sample counts and periods, callchain cumulation, branch and memory sort modes, hierarchy reports, filter toggles by thread/DSO/symbol/socket/parallelism, perf diff pairing, `hist.percentage` config parsing, and leak-free teardown after repeated report/top refreshes.
