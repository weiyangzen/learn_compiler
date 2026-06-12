# Research: sources/linux/tools/lib/perf/include/perf/core.h

## Purpose
Defines libperf's public core initialization and print callback API.

## Important APIs/Data Structures
Defines `LIBPERF_API` default visibility macro. `enum libperf_print_level` provides error, warning, info, and three debug levels. `libperf_print_fn_t` is a callback receiving level, format string, and `va_list`. Declares `libperf_init`.

## Control Flow
No control flow is implemented in the header. Users call `libperf_init` to set global libperf initialization state and optional print callback.

## Dependencies
Includes `<stdarg.h>` for `va_list`.

## Integration Points
Included by public libperf headers and used by `core.c`. Visibility macro is part of the shared-library ABI export mechanism.

## Risks
Changing enum values or callback signature is ABI-sensitive. Users that never call `libperf_init` may miss initialization performed in `core.c`, especially page-size setup for mmap users.

## Test/Build Signals
ABI checks should verify symbol visibility for `libperf_init` and stable enum/callback declarations. Runtime tests should pair with `core.c` to validate custom logging and initialization behavior.
