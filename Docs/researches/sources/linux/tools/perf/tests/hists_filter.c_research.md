# Research: sources/linux/tools/perf/tests/hists_filter.c

## Purpose
This file tests histogram filtering by thread, DSO, symbol, socket, and combined filters. It ensures filtering changes non-filtered counters while preserving original total sample, entry, and period statistics.

## Important APIs/data structures
The test uses `struct evlist`, `struct evsel`, `struct hists`, `struct hist_entry_iter`, `struct perf_sample`, and fake `struct sample` records holding resolved thread, map, symbol, and socket. Important APIs include `parse_event()`, `setup_sorting()`, `machine__resolve()`, `hist_entry_iter__add()`, `hists__collapse_resort()`, `evsel__output_resort()`, and filter functions `hists__filter_by_thread()`, `hists__filter_by_dso()`, `hists__filter_by_symbol()`, and `hists__filter_by_socket()`.

## Control flow
The suite creates two events, sets up the fake machine, configures default sorting, and adds ten fake samples per evsel with period 100. After collapse and output resort it checks baseline totals, applies each filter, validates non-filtered sample/entry/period counts, clears the filter, and finally applies thread plus DSO together.

## Dependencies
It depends on `hists_common.*`, parser and evlist utilities, machine address resolution, map/DSO reference management, and perf's histogram filtering internals.

## Integration points
This covers perf report filtering behavior, especially the contract that filter views do not rewrite base stats. It also validates that socket filtering integrates with address-location metadata.

## Risks
The expected counts depend on a deliberate collapse of one duplicate `perf main` sample. Cached fake sample references must be released, or later tests may observe stale references. Sorting changes can affect debug output but should not affect count assertions.

## Test/build signals
Registered as `DEFINE_SUITE("Filter hist entries", hists_filter)`. Failures report invalid baseline stats or mismatched non-filtered counts for a specific filter mode.
