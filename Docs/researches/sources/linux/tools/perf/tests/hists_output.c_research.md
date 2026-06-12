# Research: sources/linux/tools/perf/tests/hists_output.c

## Purpose
This file tests histogram output sorting and field selection. It validates how different `field_order` and `sort_order` settings collapse and order fake samples by command, DSO, symbol, CPU, and PID.

## Important APIs/data structures
It uses `struct hists`, `struct hist_entry`, `struct sample`, `struct perf_sample`, `struct hist_entry_iter`, and the global `field_order`/`sort_order` variables. Important APIs include `setup_sorting()`, `hist_entry_iter__add()`, `hists__collapse_resort()`, `evsel__output_resort()`, and rbtree traversal over `hists->entries`.

## Control flow
`test__hists_output()` creates a `cpu-clock` evsel and fake machine, then runs five cases. Each case sets fields/sort keys, adds the same ten fake samples, collapses and resorts output, then walks the output rbtree to assert expected order and periods. Entries and output fields are reset after each case.

## Dependencies
The file depends on `hists_common.*`, perf sorting code, event parsing, machine address resolution, and map/DSO/thread utilities.

## Integration points
This suite covers the display layer used by perf report/top style output, where user-selected sort keys must produce deterministic grouping and ordering.

## Risks
The tests are sensitive to tie-breakers and default sort semantics. They mutate global field/sort state and must reset it. Case 2 only checks the first two entries, so later ordering issues in that mode may escape this specific test.

## Test/build signals
Registered as `DEFINE_SUITE("Sort output of hist entries", hists_output)`. Failures appear as "Invalid hist entry" assertions showing a mismatch in expected comm, DSO, symbol, CPU, PID, or period.
