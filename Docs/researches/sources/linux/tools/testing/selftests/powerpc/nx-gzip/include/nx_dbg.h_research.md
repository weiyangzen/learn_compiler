# Research: sources/linux/tools/testing/selftests/powerpc/nx-gzip/include/nx_dbg.h

## Purpose
Defines debug and trace macros for NX-GZIP tests, including verbosity-gated printing and optional tracing/statistics controls.

## Important APIs/Data Structures
Exposes trace enablement macros (`nx_gzip_trace_enabled()` variants), print macros `prt`, `prt_err`, `prt_warn`, `prt_info`, and globals such as `nx_dbg`/trace flags expected from the program.

## Control Flow
NX code calls the macros around errors, warnings, and optional trace points. The macros check global debug levels before printing to stderr/stdout, keeping normal test output quieter.

## Dependencies
Includes file, stdint, stdio, time, and pthread headers. It depends on caller-provided global debug variables.

## Integration Points
Included by `gzip_vas.c` and potentially compression/decompression paths for diagnostics around hardware submission and stream processing.

## Risks
Macros with variadic printing can evaluate arguments only when enabled, so side effects in arguments would be dangerous. Missing global definitions cause link failures when debug paths are compiled.

## Test/Build Signals
Build/link success with NX programs and useful diagnostics when debug levels are raised are the validation signals.
