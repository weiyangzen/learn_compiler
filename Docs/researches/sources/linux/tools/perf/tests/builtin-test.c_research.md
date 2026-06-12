# Research: sources/linux/tools/perf/tests/builtin-test.c

## Purpose
This file implements the `perf test` command: selecting, listing, forking, running, reporting, and organizing perf's builtin regression tests and workloads.

## Important APIs and Data Structures
`generic_tests` and `arch_tests` are arrays of `struct test_suite *`. `workloads` lists built-in workload providers. `child_test` wraps a `child_process` plus suite and test-case indexes. Global options include `dont_fork`, `sequential`, `runs_per_test`, `dso_to_test`, and `test_objdump_path`.

## Control flow
`cmd_test` parses options, handles listing and workloads, initializes symbols and limits, builds the suite list, and calls `__cmd_test`. `__cmd_test` computes display width and test count, handles termination signals, runs parallel non-exclusive tests in pass one and exclusive tests in pass two, and drains child results. `start_test`, `run_test_child`, and `finish_test` handle process execution, signal trapping, fd leak checks, and result printing.

## Dependencies
It depends on perf's test declarations, subcmd option parsing, run-command helpers, symbols, hists, rlimits, color/debug output, `/proc/self/fd`, and optional script-generated test suites.

## Integration points
This is the central harness that includes the suites researched in this group, such as DSO data, evsel roundtrip, bp tests, code reading, cpu map, event update, event times, backward ring buffer, bitmap, API IO, dlfilter, and event groups.

## Risks
Parallel execution requires careful handling of exclusive tests and child cleanup. The harness aborts on fd leaks in children. Filtering by number or substring can match suites or subtests differently. Script suites are static to avoid sanitizer cleanup complexity.

## Test and Build Signals
Build signal is the `perf test` builtin linking all referenced suites. Runtime signals include `perf test list`, `perf test -v`, `perf test -S`, and workload listing/execution.
