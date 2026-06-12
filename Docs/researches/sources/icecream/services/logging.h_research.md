# Research: sources/icecream/services/logging.h

## Purpose
`logging.h` provides the inline logging surface used across the service layer: severity-based stream accessors, timestamp/prefix formatting, errno helpers, and an RAII timing block for nested trace output.

## Important APIs/Data Structures
- `VerbosityLevel` defines `Error`, `Warning`, `Info`, and `Debug`.
- Global stream pointers `logfile_info`, `logfile_warning`, `logfile_error`, and `logfile_trace` are the runtime-selected sinks.
- Inline helpers `log_info()`, `log_warning()`, `log_error()`, `trace()`, `log_perror()`, and `log_perror_trace()` provide consistent formatting.
- `log_block` measures duration between construction and destruction while indenting nested scopes.
- `toString()` is a generic stream-based conversion helper.

## Control Flow
- Each severity helper emits timestamps and prefixes only if its sink exists; otherwise it falls back to `stderr`.
- `log_block` increments a static nesting counter on entry and decrements it on destruction, logging the elapsed milliseconds.

## Dependencies
- Standard streams, strings, `strerror`, process ID, and time APIs.
- Runtime sink initialization from `logging.cpp`.

## Integration Points
- Included by nearly every service helper in the listed subset.
- `log_block` is suitable for scoped profiling in build scheduling or transport paths.
- `setup_debug()` and related functions are declared here and implemented in `logging.cpp`.

## Risks
- The inline functions depend on global mutable state, so misuse before `setup_debug()` can route output unexpectedly.
- `log_block` uses `strdup()` and manual `free()`, which is unusual in an otherwise C++ interface.

## Test/Build Signals
- The main signal is broad compilation: many files include this header.
- Test-specific log marker support lives in `logging.cpp`, not here, so this header is mostly a build-time dependency.
