# Research: sources/linux/tools/perf/tests/hists_cumulate.c

## Purpose
This file tests histogram child-period cumulation and callchain output. It verifies self periods, accumulated child periods, sorting, and callchain node sequences under combinations of callchain enabled/disabled and cumulation enabled/disabled.

## Important APIs/data structures
Important structures include `struct sample`, `struct hists`, `struct hist_entry`, `struct hist_entry_iter`, `struct perf_sample`, `struct callchain_node`, and `struct callchain_list`. It uses `hist_iter_normal`, `hist_iter_cumulative`, `hist_entry_iter__add()`, `hists__collapse_resort()`, `evsel__output_resort()`, and global `symbol_conf` callchain flags.

## Control flow
`test__hists_cumulate()` creates an evlist with `cpu-clock`, builds the shared fake machine, and runs four test functions. Each test configures `symbol_conf`, toggles the evsel `CALLCHAIN` sample bit, sets sorting and callchain parameters, adds fake samples with fixed callchains, and validates the output tree against expected `struct result` and optional `struct callchain_result` arrays. Entries are deleted after each case.

## Dependencies
It depends on the hists fixture in `hists_common.*`, perf event parsing, machine resolution, callchain registration, sort setup, symbol configuration, and rbtrees.

## Integration points
This is a regression suite for perf report-style child overhead. It exercises the same path used when samples include callchains and perf must cumulate ancestor costs.

## Risks
The test mutates global `symbol_conf` and `callchain_param`, so missed resets can affect adjacent tests. Expected order is sensitive to sort keys and tie-breakers. A TODO notes incomplete handling of multiple child callchain nodes.

## Test/build signals
Registered as `DEFINE_SUITE("Cumulate child hist entries", hists_cumulate)`. Failures identify incorrect hist entry count/content, child period, self period, or callchain sequence.
