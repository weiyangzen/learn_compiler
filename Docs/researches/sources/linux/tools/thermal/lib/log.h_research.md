# Research: sources/linux/tools/thermal/lib/log.h

## Purpose
This header declares thermal-tools logging APIs and defines convenience macros for syslog-level messages. It also provides a local `__maybe_unused` attribute fallback.

## Important APIs/Data Structures
Important definitions are `TO_SYSLOG`, `TO_STDOUT`, `TO_STDERR`, `DEBUG()`, `INFO()`, `NOTICE()`, `WARN()`, `ERROR()`, `CRITICAL()`, `ALERT()`, and `EMERG()`. It declares `logit()`, `log_init()`, `log_str2level()`, and `log_exit()`.

## Control Flow
There is no runtime control flow in the header. Macro expansion attaches function/line context for `DEBUG()` and maps the other macros to syslog priorities.

## Dependencies
The header depends on `<syslog.h>` for priority constants and on `log.c` for implementation.

## Integration Points
It is included by `thermal-tools.h` and therefore becomes the logging interface for thermal-engine, thermometer, and lib helpers.

## Risks
The macros evaluate variadic arguments directly and assume GNU-style `##__VA_ARGS__`. Callers must call `log_init()` before expecting meaningful routing options.

## Test/Build Signals
Build success with users of `ERROR()`/`INFO()` confirms macro compatibility. Runtime signal is correct routing after `log_init()`.
