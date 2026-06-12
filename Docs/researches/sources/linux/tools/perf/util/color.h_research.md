# Research: sources/linux/tools/perf/util/color.h

## Purpose
Declares ANSI color constants, color configuration, and formatted color output helpers.

## Important APIs/data structures
Defines escape string constants such as `PERF_COLOR_RED`, `PERF_COLOR_RESET`, `PERF_COLOR_DELETE_LINE`, and thresholds `MIN_GREEN`/`MIN_RED`. Declares `perf_use_color_default` and all color formatting functions.

## Control flow
No runtime control flow is implemented here. The header documents that `perf_use_color_default` stores `color.ui` behavior.

## Dependencies
Includes Linux compiler annotations, stdio, and stdarg.

## Integration points
Used throughout perf UI/reporting code for consistent terminal color and percent coloring.

## Risks
`COLOR_MAXLEN` assumes the longest supported ANSI sequence length. Consumers must account for disabled color returning plain text.

## Test/build signals
Build checks should include printf-format annotation validation. Runtime checks live in `color.c` and config parsing in `color_config.c`.
