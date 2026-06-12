# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/diag/fw_tracer.c

## Purpose
Implements mlx5 firmware tracing: allocates trace buffers, reads firmware string databases, owns tracer registers, parses trace events, emits tracepoints, and saves recent traces for devlink diagnostics.

## Important APIs/Data Structures
- Lifecycle APIs: `mlx5_fw_tracer_create()`, `mlx5_fw_tracer_init()`, `mlx5_fw_tracer_cleanup()`, `mlx5_fw_tracer_destroy()`, and `mlx5_fw_tracer_reload()`.
- Event APIs: `mlx5_fw_tracer_trigger_core_dump_general()` and `mlx5_fw_tracer_get_saved_traces_objects()`.
- Internal workers handle ownership changes, string DB reads/updates, and available trace blocks.
- Hash/list state tracks multi-part firmware strings until timestamp events make them printable.

## Control Flow
Create checks tracer capability, allocates a single-thread workqueue, DMA log buffer, strings DB, and saved trace array. Init allocates a PD/mkey, registers an EQ notifier, acquires ownership, programs MTRC config/control registers, and arms events. Trace-available work copies blocks from the DMA ring, parses string/timestamp events, reconstructs message parameters, emits `trace_mlx5_fw()`, and saves the formatted message. Cleanup reverses notifier, ownership, mkey, and PD state; reload recreates the strings DB after firmware updates.

## Dependencies
Depends on mlx5 register access, EQ notifier callbacks, DMA mapping, mkey/PD allocation, workqueues, tracepoints, devlink fmsg, and firmware MTRC register formats.

## Integration Points
Core device diagnostics call create/init/cleanup/destroy. Devlink health/reporting code can retrieve saved traces. Firmware events arrive through the mlx5 EQ notifier chain.

## Risks
Ownership can be denied and later granted asynchronously, so start failures are intentionally nonfatal. The parser mutates firmware format strings when replacing `%llx`, and invalid specs are marked `BAD_FORMAT`. Buffer wrap detection relies on timestamp consistency; lost events are reported but not recovered.

## Test/Build Signals
Build requires tracing and mlx5 diagnostics. Runtime signals include `mlx5_fw` trace events, successful devlink saved trace dumps, no DMA/mkey leaks across reload, and graceful `-EOPNOTSUPP` on unsupported firmware.
