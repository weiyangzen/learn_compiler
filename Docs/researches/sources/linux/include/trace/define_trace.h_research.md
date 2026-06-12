# Research: sources/linux/include/trace/define_trace.h

## Purpose
This header is the creation pass for Linux tracepoint headers. When `CREATE_TRACE_POINTS` is defined, it re-includes the selected trace event header with macros redefined so declarations become storage definitions, tracepoint callbacks, perf hooks, BPF hooks, and optional Rust call helpers.

## Important APIs/Data Structures
The important APIs are macro rewrites for `TRACE_EVENT`, `TRACE_EVENT_CONDITION`, `TRACE_EVENT_FN`, `TRACE_EVENT_SYSCALL`, `DEFINE_EVENT`, `DEFINE_EVENT_PRINT`, `DECLARE_TRACE`, and related variants. These lower to `DEFINE_TRACE()`, `DEFINE_TRACE_FN()`, or `DEFINE_TRACE_SYSCALL()`.

## Control Flow
The file first undefines `CREATE_TRACE_POINTS` to prevent recursive generation. It maps trace declaration macros to definition macros, computes `TRACE_INCLUDE_FILE` and `TRACE_INCLUDE_PATH`, defines `TRACE_HEADER_MULTI_READ`, and includes the target trace header again. After that pass, open-coded `DECLARE_TRACE*` macros are disabled, and if `TRACEPOINTS_ENABLED` is set it includes `trace_events.h`, `perf.h`, and `bpf_probe.h` to emit event metadata and probe support. It then undefines its local macro state and restores `CREATE_TRACE_POINTS`.

## Dependencies
It depends on `linux/stringify.h`, the trace header selected by `TRACE_INCLUDE(TRACE_INCLUDE_FILE)`, and optional tracepoint support headers under `include/trace/`. It assumes the included trace header follows the conventional include guard plus trailing `#include <trace/define_trace.h>` pattern.

## Integration Points
Trace event headers include this file outside their include guard. C files that define `CREATE_TRACE_POINTS` before including an event header trigger this definition pass. Rust helper generation is gated by `CREATE_RUST_TRACE_POINTS`.

## Risks
Incorrect `TRACE_INCLUDE_PATH` or `TRACE_INCLUDE_FILE` breaks generation. Macro leakage can corrupt later trace headers, so the cleanup section is critical. New trace macro families must be added here or they will not produce definitions.

## Test/Build Signals
Expected signals are one tracepoint definition per event, no recursive include loops, no unresolved `__tracepoint_*` symbols, and successful builds with `TRACEPOINTS_ENABLED`, perf, BPF, syscall, conditional, and Rust-helper configurations.
