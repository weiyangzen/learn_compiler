# Research: sources/linux/kernel/trace/trace_stat.h

## Purpose
`trace_stat.h` declares the public interface for tracers that want to expose one-shot statistic files through `trace_stat.c`.

## Important APIs/Data Structures
- `struct tracer_stat` contains the stat file name and callback set: `stat_start`, `stat_next`, optional `stat_cmp`, required `stat_show`, optional `stat_release`, and optional `stat_headers`.
- `register_stat_tracer()` creates a tracefs stat file for a `tracer_stat`.
- `unregister_stat_tracer()` removes the stat file and releases its session.

## Control Flow
A tracer fills a persistent `struct tracer_stat` and registers it. When users read the resulting tracefs file, `trace_stat.c` invokes the callbacks declared here to snapshot, sort, display, and release entries.

## Dependencies
The header depends on `linux/seq_file.h` for `struct seq_file` and on the kernel's `cmp_func_t` type for optional sorting.

## Integration Points
The implementation is in `trace_stat.c`. Tracer modules or built-in tracer code include this header to publish histogram-like or summary data under tracefs.

## Risks
- Callback ownership is contract-based; `stat_release()` must match whatever allocation or reference scheme `stat_start()` and `stat_next()` use.
- The `name` field becomes a tracefs filename, so callers must provide a valid, stable string.
- Missing required callbacks cause registration failure.

## Test/Build Signals
Build failures indicate callback signature drift. Runtime signals are successful registration and removal of tracefs files under `trace_stat`.
