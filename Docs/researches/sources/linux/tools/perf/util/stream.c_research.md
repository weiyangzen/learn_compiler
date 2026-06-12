# Research: sources/linux/tools/perf/util/stream.c

## Purpose

`stream.c` compares hot callchain streams between two perf datasets. It extracts the top N hottest callchain nodes per evsel, matches equivalent callchains, and reports matched and unmatched hot streams.

## Important APIs and Data Structures

Public APIs include `evlist__create_streams()`, `evlist_streams__delete()`, `evsel_streams__entry()`, `evsel_streams__match()`, and `evsel_streams__report()`. The main structures are `struct stream`, `struct evsel_streams`, and `struct evlist_streams`, declared in `stream.h`.

## Control Flow

Creation allocates stream arrays for each evsel, resorts histograms for output, walks each histogram entry's sorted callchain tree, and keeps the highest-hit callchain nodes using a simple replace-the-smallest policy. Matching iterates base streams and searches the paired evsel streams with `callchain_cnode_matched()`, linking matched nodes both ways. Reporting prints matched pairs, hot streams only in the base dataset, and hot streams only in the paired dataset.

## Dependencies

The file depends on histogram and callchain data from `hist.h`, sort-triggered histogram output ordering from `sort.h`, evlist/evsel iteration, debug helpers, Linux zalloc helpers, stdlib, and inttypes.

## Integration Points

It is used by perf diff or stream-comparison workflows that compare old and new perf.data callchains. It relies on `hists__output_resort()`, `callchain_total_hits()`, `callchain_avg_cycles()`, `callchain_list__sym_name()`, and callchain node matching helpers.

## Risks

The top-N selection is intentionally simple and not stable for equal hit counts. Stream objects point at callchain nodes owned by histograms, so histogram lifetimes must exceed stream reporting. Output goes directly to stdout rather than a configurable perf output file. Division by `streams_hits` assumes nonzero callchain hits.

## Test and Build Signals

Signals include creating/deleting streams for multiple evsels, top-N selection with more callchains than capacity, matching identical and different callchains, reporting base-only and pair-only streams, and running under datasets with empty callchains.
