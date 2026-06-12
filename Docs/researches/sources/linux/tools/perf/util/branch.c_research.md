# Research: sources/linux/tools/perf/util/branch.c

## Purpose
Implements helpers for classifying and summarizing sampled branch-stack entries.

## Important APIs/data structures
- `branch_type_count()` increments type, direction, and page-crossing counters.
- `branch_type_name()`, `branch_new_type_name()`, `get_branch_type()`, and `branch_spec_desc()` translate perf branch metadata to display strings.
- `branch_type_stat_display()` and `branch_type_str()` format aggregate branch statistics.

## Control flow
Counting ignores unknown types and zero source addresses, distinguishes extended ABI branch types, tracks conditional forward/backward branches, and records 4K/2M boundary crossings. Display functions total counts, print percentages, and produce compact label strings.

## Dependencies
Depends on `branch.h`, perf branch type constants from `linux/perf_event.h`, and `scnprintf` from Linux kernel-style helpers.

## Integration points
Used by perf report/script/stat paths that display branch stack classifications and branch statistics.

## Risks
`branch_new_type_name()` uses compile-time architecture checks instead of session architecture, so cross-architecture analysis can show generic or wrong extended names. Percentage totals exclude some auxiliary counters from denominator choices.

## Test/build signals
Unit-style validation can feed synthetic `branch_flags` and verify counts, names, and formatting for known, extended, and invalid branch types.
