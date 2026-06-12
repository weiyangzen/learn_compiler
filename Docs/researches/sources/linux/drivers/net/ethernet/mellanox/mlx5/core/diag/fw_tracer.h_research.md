# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer.h

## Purpose
Defines firmware-tracer constants, state structures, firmware event layouts, and public tracer lifecycle APIs.

## Important APIs/Data Structures
- `struct mlx5_fw_tracer` holds device pointer, notifier, workqueue, string DB, DMA buffer, saved traces, parser hash, ready list, locks, and state bits.
- `struct mlx5_fw_trace_data` is the saved devlink-visible trace record.
- `struct tracer_string_format` and `struct tracer_event` model parsed multi-part firmware strings and timestamp events.
- Constants define buffer size, strings DB reads, max params, saved trace count, and timestamp masks.

## Control Flow
No standalone execution occurs here. The implementation uses these definitions to progress from software allocation, to hardware init, to event parsing, to cleanup/reload.

## Dependencies
Depends on mlx5 core device definitions, Linux mlx5 driver headers, workqueues, mutex/list/hash primitives through included kernel context, and devlink fmsg types used by prototypes.

## Integration Points
Included by `fw_tracer.c`, the firmware tracepoint header, and diagnostics users that create, destroy, reload, or dump firmware traces.

## Risks
Constants encode firmware ABI expectations. Changing buffer geometry, `TRACER_MAX_PARAMS`, or saved trace ring size affects parser correctness and memory footprint. The saved trace array is large and embedded in the tracer object.

## Test/Build Signals
Compile signals catch ABI field layout drift. Runtime validation comes from successful tracer init, trace decoding, reload after strings DB update, and devlink trace dumps.
