# Research: sources/llvm-project/compiler-rt/lib/nsan/nsan_flags.inc

## Purpose
This include file is the canonical NSan runtime flag list. It is macro-expanded by the flag struct, default setter, and flag parser registration code.

## Important APIs/Data Structures
Each entry uses `NSAN_FLAG(Type, Name, DefaultValue, Description)`. Flags include `halt_on_error`, `resume_after_warning`, `suppressions`, `resume_after_suppression`, `log2_max_relative_error`, `log2_absolute_error_threshold`, `disable_warnings`, `enable_check_stats`, `enable_warning_stats`, `enable_loadtracking_stats`, `poison_in_free`, `print_stats_on_exit`, `check_nan`, and `check_cmp`.

## Control Flow
There is no direct control flow. Preprocessor flow requires callers to define `NSAN_FLAG` before inclusion; otherwise the file emits an error. Different includers transform the same list into fields, defaults, and parser registrations.

## Dependencies
The file is intentionally standalone but is consumed by `nsan_flags.h` and `nsan_flags.cpp`.

## Integration Points
Runtime behavior in `nsan.cpp`, `nsan_allocator.cpp`, `nsan_stats.cpp`, and `nsan_suppressions.cpp` depends on these flag names and defaults. Users set these options through `NSAN_OPTIONS` or weak default options.

## Risks
Defaults are product behavior. For example, `halt_on_error=true` makes first warning fatal by default, while `resume_after_warning=true` controls propagation after diagnostics. Renaming a flag breaks user options and parser compatibility.

## Test/Build Signals
Build failures occur if macro inclusion is malformed. Runtime validation comes from `NSAN_OPTIONS=help=1`, option parsing, and behavioral tests for warnings, stats, suppressions, NaN checking, comparison checking, and free poisoning.
