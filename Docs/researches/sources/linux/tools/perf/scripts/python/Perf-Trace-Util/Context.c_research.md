# Research: sources/linux/tools/perf/scripts/python/Perf-Trace-Util/Context.c

## Purpose

`Context.c` implements the Python `perf_trace_context` extension used by `perf script` Python handlers to query common trace fields, instruction bytes, source locations, itrace options, and perf config.

## Important APIs/Data Structures

Helpers include `get_args()` and `get_scripting_context()`. Exported Python methods include `common_pc`, `common_flags`, `common_lock_depth`, `perf_sample_insn`, `perf_set_itrace_options`, `perf_sample_srcline`, `perf_sample_srccode`, and `perf_config_get`.

## Control Flow

Python handlers pass the context capsule supplied by perf. Methods unpack the capsule to `struct scripting_context *`, read fields from `sample`, `al`, `session`, or perf config, and return Python integers, bytes, strings, tuples, or status values. Module initialization registers the methods and publishes `perf_script_context`.

## Dependencies

It depends on Python C API headers and perf utility headers for config, trace events, symbols, maps, auxtrace, session, srcline, and source-code lookup. Common-field methods are conditional on `HAVE_LIBTRACEEVENT`.

## Integration Points

Scripts import from `perf_trace_context`; `arm-cs-trace-disasm.py`, `check-perf-trace.py`, and sample-analysis scripts rely on this extension for context and source metadata.

## Risks

Capsule pointer validity is controlled by perf script. Source and instruction helpers depend on map/thread/DSO resolution. `perf_set_itrace_options()` refuses to override options once set and returns status codes that callers must interpret.

## Test/Build Signals

Build perf Python scripting support and run `check-perf-trace.py` for common fields. Run source-aware scripts on sampled data to validate `perf_sample_srcline()` and `perf_sample_srccode()`.
