# Research: sources/llvm-project/lldb/examples/summaries/cocoa/Logger.py

## Purpose

`Logger.py` provides lightweight optional logging for the LLDB Cocoa formatter examples. By default it is a no-op; global debug variables can route formatter diagnostics to stdout or a file.

## Important APIs and Data Structures

- `NopLogger`, `StdoutLogger`, and `FileLogger` implement `write`, `flush`, and `close`.
- `Logger` chooses an implementation based on `_lldb_formatters_debug_level` and `_lldb_formatters_debug_filename`.
- `Logger.__rshift__()` supports the formatter idiom `logger >> "message"`.
- `_log_caller()` can record caller stack details when debug level is high.

## Control Flow

Constructing `Logger` checks global debug settings. With no positive debug level it delegates to `NopLogger`. With a filename it appends to that file; otherwise it prints to stdout. Higher debug levels enable autoflush and caller logging. Writes delegate to the selected implementation and optionally flush.

## Dependencies

The file depends on Python `sys`, `os.path`, and `inspect`. It has no direct LLDB dependency, but the formatter modules import it through `lldb.formatters.Logger`.

## Integration Points

Every Cocoa formatter in this group creates `Logger()` instances and often uses `logger >> ...` for diagnostics. Users can enable logging by setting globals in the `lldb.formatters.Logger` module namespace.

## Risks

Global debug variables are intentionally undeclared and accessed through broad `try`/`except`, so misconfiguration silently disables logging. Caller logging uses `inspect.stack()`, which is slow. File logging opens the file during logger construction and falls back to `formatters.log` or stdout on failure.

## Test/Build Signals

Signals include no output by default, stdout output when `_lldb_formatters_debug_level > 0`, autoflush when the level is greater than `1`, caller data when greater than `2`, and file append behavior when `_lldb_formatters_debug_filename` is set.
