# Research: sources/linux/tools/perf/util/stream.h

## Purpose

`stream.h` declares the hot-callchain stream comparison API used to compare callchain-heavy perf data across event lists.

## Important APIs and Data Structures

`struct stream` stores a hot callchain node and its matched pair node. `struct evsel_streams` stores a bounded stream array for one evsel, the evsel pointer, stream capacity/count, and total stream hits. `struct evlist_streams` stores all per-evsel stream collections. Public APIs cover allocation, deletion, evsel lookup, matching, and reporting.

## Control Flow

Callers create streams from an evlist, retrieve matching per-evsel stream sets, call `evsel_streams__match()` between base and pair data, then call `evsel_streams__report()` to print comparison results. The stream objects remain views over histogram-owned callchain nodes.

## Dependencies

The header forward-declares `struct callchain_node`, `struct evlist`, and `struct evsel`, avoiding the heavier histogram include graph.

## Integration Points

This interface connects perf diff-style workflows to histogram callchain data. It is implemented by `stream.c` and relies on callchain node comparison and formatting helpers from histogram code.

## Risks

The API exposes raw pointers to callchain nodes and evsels without ownership transfer. Callers must manage lifetime and pair the correct old/new evsel streams. No output destination is passed to the report API.

## Test and Build Signals

Signals include successful inclusion by diff/report code, correct allocation for evlist sizes, matching across corresponding evsels, deletion without leaks, and reporting after histogram lifetimes are preserved.
