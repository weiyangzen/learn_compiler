# Research: sources/linux/tools/perf/scripts/python/Perf-Trace-Util/lib/Perf/Trace/Core.py

## Purpose

`Core.py` provides Python helper functions for perf script handlers, paralleling the Perl `Perf::Trace::Core` module.

## Important APIs/Data Structures

`autodict()` builds nested `defaultdict` structures. Global dictionaries `flag_fields` and `symbolic_fields` store field metadata. Helpers include `define_flag_field`, `define_flag_value`, `define_symbolic_field`, `define_symbolic_value`, `flag_str`, `symbol_str`, `trace_flag_str`, `taskState`, and `EventHeaders`.

## Control Flow

Generated metadata calls definition helpers. Event handlers call `flag_str()` or `symbol_str()` to decode numeric values. `EventHeaders` wraps common event fields and offers nanosecond timestamp formatting.

## Dependencies

It depends on Python `collections.defaultdict` only.

## Integration Points

Python perf scripts import this module from `PERF_EXEC_PATH` to decode trace event fields and common flags. `check-perf-trace.py` is the direct smoke-test consumer.

## Risks

Unknown bits and unknown symbolic values return empty strings. `trace_flag_str()` iterates dictionary insertion order, so definitions rely on current literal order. `taskState()` covers only a small state subset.

## Test/Build Signals

Run `check-perf-trace.py` with perf script data containing flag and symbolic fields; decoded values should appear rather than raw integers.
