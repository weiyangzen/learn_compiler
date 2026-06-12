# Research: sources/linux/tools/lib/perf/core.c

## Purpose
Provides libperf global initialization and print dispatch.

## Important APIs/Data Structures
Defines `libperf_print` and `libperf_init`. Maintains static `libperf_print_fn_t __libperf_pr`, defaulting to `__base_pr`, which writes formatted output to stderr. `libperf_init` also initializes the global `page_size` from `sysconf(_SC_PAGE_SIZE)`.

## Control Flow
Before initialization, messages go to stderr through `vfprintf`. `libperf_init` stores a caller-supplied print callback, which can be NULL to suppress printing. `libperf_print` checks the callback, starts a `va_list`, forwards level and format, and closes the varargs.

## Dependencies
Uses libc stdio/stdarg/unistd, `perf/core.h`, `internal/lib.h`, and `internal.h` for shared libperf globals.

## Integration Points
Other libperf code uses internal print helpers that route to `libperf_print`. Mmap and evlist code depend on `page_size` being initialized before mmap sizing.

## Risks
Calling mmap-related APIs before `libperf_init` may leave `page_size` unset unless initialized elsewhere. Print callback lifetime and thread-safety are caller responsibilities.

## Test/Build Signals
Tests should verify default stderr printing, NULL callback suppression, custom callback invocation with levels, and page-size initialization before mmap path usage.
