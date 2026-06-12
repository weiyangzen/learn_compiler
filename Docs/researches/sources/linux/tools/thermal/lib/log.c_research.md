# Research: sources/linux/tools/thermal/lib/log.c

## Purpose
This file implements the logging backend for thermal tools. It routes messages to syslog, stderr, and/or stdout based on initialization options and provides string-to-syslog-level conversion.

## Important APIs/Data Structures
Public functions are `log_str2level()`, `logit()`, `log_init()`, and `log_exit()`. Static state includes `__ident`, `__options`, and the `loglvl[]` table mapping syslog numeric levels to strings.

## Control Flow
`log_init()` validates options, level, and ident, stores global state, and opens syslog with a mask when requested. `logit()` formats a variadic message to all enabled destinations. `log_str2level()` scans the level table and defaults to `LOG_DEBUG` on unknown input. `log_exit()` closes syslog.

## Dependencies
It depends on C varargs, stdio, string handling, syslog, and declarations/macros from `log.h`.

## Integration Points
Included through `thermal-tools.h` by `thermal-engine` and `thermometer`, and directly used by shared thermal utilities. Higher-level macros such as `INFO()` and `ERROR()` expand to `logit()`.

## Risks
`logit()` reuses the same `va_list` for multiple output sinks, which is not portable without `va_copy()`. Unknown log levels silently become debug. Global state makes logging process-wide and not thread-local.

## Test/Build Signals
Build success confirms macro/API alignment with `log.h`. Runtime signals are messages appearing at selected destinations and `log_init()` returning `0` for valid level/ident/options.
