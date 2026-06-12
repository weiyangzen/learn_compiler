# Research: sources/linux/tools/lib/perf/internal.h

## Purpose

`internal.h` centralizes libperf's internal logging wrappers. It provides a consistent `libperf:` prefix and level-specific macros for errors, warnings, information, and debug output.

## Important APIs and Data Structures

The file declares `libperf_print(enum libperf_print_level level, const char *format, ...)` with a printf-format attribute. Macros `pr_err`, `pr_warning`, `pr_info`, `pr_debug`, `pr_debug2`, and `pr_debug3` all expand through `__pr()` and prepend `libperf:` to the format string.

## Control Flow

Callers invoke a level-specific macro, which forwards the formatted message and level to `libperf_print()`. The actual sink is configured elsewhere through libperf initialization, as shown by tests defining a local `libperf_print` callback and calling `libperf_init()`.

## Dependencies

The header depends on `perf/core.h` for `enum libperf_print_level`. It is included by implementation files such as `mmap.c` that need internal diagnostics.

## Integration Points

`mmap.c` uses `pr_debug`, `pr_debug2`, and `pr_debug3` while finding ranges in overwrite ring buffers. The perf tests install stderr-backed print callbacks to make internal diagnostics available during failures.

## Risks

The printf attribute protects format checking only when compilers honor it. Because macros inject a prefix into every message, callers should pass complete format strings and avoid already-prefixed text. Logging callbacks must be initialized before messages are expected to be visible.

## Test and Build Signals

Build signals include format-string warnings for bad calls. Runtime signals include libperf tests routing messages to stderr through their local callback and debug logs from mmap range handling when high debug levels are enabled.
