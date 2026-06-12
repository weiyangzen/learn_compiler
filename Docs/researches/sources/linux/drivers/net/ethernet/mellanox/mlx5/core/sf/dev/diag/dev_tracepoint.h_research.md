# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/sf/dev/diag/dev_tracepoint.h

## Purpose
This header defines tracepoints for SF auxiliary device add and delete events.

## Important APIs/Data Structures
It declares event class `mlx5_sf_dev_template` and defines `mlx5_sf_dev_add` and `mlx5_sf_dev_del`. Trace payload includes parent device name, `mlx5_sf_dev` pointer, auxiliary ID, hardware function ID, and user SF number.

## Control Flow
There is no normal C control flow. The tracepoint macros generate trace event code when included with `CREATE_TRACE_POINTS`; otherwise they provide trace declarations.

## Dependencies
It depends on Linux tracepoint infrastructure, mlx5 driver types, and `sf/dev/dev.h`. The final `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` values must match the file location for generated trace code.

## Integration Points
`sf/dev/dev.c` defines `CREATE_TRACE_POINTS` before including this header, making it the tracepoint definition site. Device add/remove paths call `trace_mlx5_sf_dev_add()` and `trace_mlx5_sf_dev_del()`.

## Risks
Tracepoint format is ABI-like for tooling; renaming fields or changing payload types can break scripts. The trace fast-assign dereferences `sfdev`, so callers must pass a live `mlx5_sf_dev`.

## Test/Build Signals
Build validates trace include paths. Runtime validation uses ftrace/perf to observe SF auxiliary device add/delete events with correct function IDs and SF numbers.
