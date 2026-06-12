# Research: sources/linux/tools/perf/util/color.c

## Purpose
Centralizes ANSI color output and percent/value color selection for perf text displays.

## Important APIs/data structures
Defines global `perf_use_color_default` and exports `color_vsnprintf`, `color_vfprintf`, `color_snprintf`, `color_fprintf`, `get_percent_color`, `percent_color_fprintf`, `value_color_snprintf`, `percent_color_snprintf`, and `percent_color_len_snprintf`.

## Control flow
Formatting helpers lazily auto-detect color when `perf_use_color_default < 0`, based on terminal or pager use. They add color prefix/reset around formatted text when enabled. Percent helpers choose red for absolute values at least `MIN_RED`, green above `MIN_GREEN`, and normal otherwise.

## Dependencies
Depends on Linux string formatting helpers, pager state, stdio, math, unistd, and `color.h`.

## Integration points
Used by reports and callchain formatting to color overhead percentages and other values.

## Risks
The auto-detected global is shared by stdout and arbitrary `FILE *` paths, so first use can influence later output. Return values intentionally exclude color escape bytes for file printing, which callers must understand.

## Test/build signals
Test TTY, non-TTY, pager, forced color settings, threshold boundaries, and truncation behavior in snprintf wrappers.
