# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/arg_parsing.c

## Purpose

`arg_parsing.c` tests selftest filter parsing helpers. It verifies comma-separated test filters, subtest filters, wildcard wrapping behavior, duplicate merging, comment stripping, whitespace trimming, and no-final-newline handling for filter files.

## Important APIs and Data Structures

The local helpers `init_test_filter_set()` and `free_test_filter_set()` manage `struct test_filter_set`. Test targets are `parse_test_list()` and `parse_test_list_file()` from the selftest helper layer. Assertions inspect `set.cnt`, test names, subtest counts, and subtest names.

## Control flow

`test_parse_test_list()` repeatedly parses different inline filter strings, checks the resulting structure, and frees it between cases. `test_parse_test_list_file()` creates a temporary file under `/tmp`, writes filters with comments, duplicates, and whitespace, fsyncs it, parses it, validates the deduplicated output, then frees state and removes the file. `test_arg_parsing()` runs both as subtests.

## Dependencies

The file depends on `test_progs.h`, `testing_helpers.h`, libc file APIs, temporary file creation, and the selftest parser implementation. It does not load BPF programs.

## Integration points

This test protects the command-line and file-based test selection interface used by the BPF selftest runner. Correct parsing matters for developers and CI jobs that select subsets of tests and subtests.

## Risks

Memory ownership is manual; parsed names and subtest strings must be freed exactly once. The test encodes exact parser behavior for wildcard mode and duplicate handling, so intentional parser policy changes require synchronized test updates.

## Test and Build Signals

Success is both subtests passing without assertion failures and the temporary file being removed. Build signals are limited to helper declarations and parser symbols linking correctly.
