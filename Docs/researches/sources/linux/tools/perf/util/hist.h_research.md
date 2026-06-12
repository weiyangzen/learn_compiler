# Research: sources/linux/tools/perf/util/hist.h

## Purpose

`hist.h` declares perf histogram types and APIs used to aggregate samples, organize output columns, manage filters, support hierarchy/TUI browsing, and connect histogram storage to evsels.

## Important APIs/Data Structures

`enum hist_filter` defines filter-bit positions, while `enum hist_column` enumerates output/sort columns for symbols, DSOs, threads, branch endpoints, memory fields, latency fields, callchain branch details, and more.

Core structures are `struct hists`, `struct hist_entry`, `struct he_stat`, `struct he_mem_stat`, `struct hist_entry_iter`, `struct hist_iter_ops`, `struct perf_hpp`, `struct perf_hpp_fmt`, `struct perf_hpp_list`, `struct hists_evsel`, and `struct block_hist`. Inline helpers map between `struct evsel` and `struct hists`, inspect callchains/pairs, add pair links, compute percent limits, and skip inactive hpp formats.

The public API covers adding entries, iterator ingestion, sorting/collapsing/output resort, deleting/decaying entries, stats counters, filters, column widths, matching/linking diff histograms, hpp field registration/setup, TUI hooks, branch cycle accounting, config parsing, hierarchy traversal, and title/header formatting.

## Control Flow

The header establishes the contracts implemented by `hist.c` and related hpp/sort/UI files. Callers allocate or obtain an evsel, use `evsel__hists()` to access its histogram state, add samples with `hists__add_entry()` or `hist_entry_iter__add()`, then collapse/resort/filter before printing or browsing.

Output formatting is driven through `perf_hpp_list`: column formats are registered on `fields` and sort formats on `sorts`, and each `perf_hpp_fmt` supplies header, width, color, entry, compare, collapse, sort, equality, and cleanup callbacks.

## Dependencies

The header includes Linux rbtree/types and perf modules for callchains, color, event stats, evsel, map symbols, memory events, mutexes, samples, sparklines, and stats. It conditionally depends on slang UI key symbols and TUI implementations when `HAVE_SLANG_SUPPORT` is enabled.

## Integration Points

The evsel object configuration uses `struct hists_evsel` so every evsel can carry histogram state. Sort and report code register `perf_hpp_fmt` instances declared here. UI code consumes browser/timer/block-hist declarations, while non-slang builds get no-op inline stubs.

## Risks

`struct hist_entry` is large and contains many optional ownership-bearing pointers; ABI-like assumptions inside perf modules can break if layout changes without matching allocation and delete logic. The flexible `callchain[0]` member must remain last. Filter bits and column ids are shared across many files, so inserting values requires checking all switch statements, format arrays, and saved assumptions. Non-slang stubs return success without UI behavior, which is intentional but can hide missing feature coverage in minimal builds.

## Test/Build Signals

Compilation across report/top/diff/TUI and non-TUI builds is the main declaration signal. Runtime signals include successful histogram initialization for evsels, correct output column registration, stable sorting/filtering, TUI fallback behavior when slang is absent, hierarchy navigation, and correct formatting of histogram headers and rows.
