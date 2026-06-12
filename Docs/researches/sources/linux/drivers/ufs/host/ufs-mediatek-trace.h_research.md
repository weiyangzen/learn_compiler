# Research: sources/linux/drivers/ufs/host/ufs-mediatek-trace.h

## Purpose
This header declares MediaTek UFS tracepoints for driver events and clock-scaling transitions. It is included by `ufs-mediatek.c` with `CREATE_TRACE_POINTS` to instantiate trace events.

## Important APIs/Data Structures
`TRACE_EVENT(ufs_mtk_event)` records an event type and data word. `TRACE_EVENT(ufs_mtk_clk_scale)` records the clock name, direction, and resulting clock rate. `TRACE_SYSTEM` is `ufs_mtk`, and `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` point trace generation back to this driver directory.

## Control Flow
There is no normal control flow. The tracepoint macros generate static tracepoint definitions and fast paths. Runtime calls in `ufs-mediatek.c` use `trace_ufs_mtk_event()` and `trace_ufs_mtk_clk_scale()`.

## Dependencies
The header depends on Linux tracepoint infrastructure and correct inclusion discipline: declaration guards allow multi-read trace generation, and the final `#include <trace/define_trace.h>` must see the include path/file macros.

## Integration Points
The MediaTek driver emits `ufs_mtk_event` from event notification and `ufs_mtk_clk_scale` after clock parent/rate changes. These tracepoints integrate with ftrace/perf tracing for debugging UIC errors and DVFS behavior.

## Risks
Changing field names or event signatures breaks userspace trace consumers. Incorrect include path macros can break trace generation. `ufs_mtk_clk_scale` assumes the caller passes a valid clock name string.

## Test/Build Signals
Compile with `CONFIG_SCSI_UFS_MEDIATEK` and tracing enabled. Runtime validation is visibility of `ufs_mtk:ufs_mtk_event` and `ufs_mtk:ufs_mtk_clk_scale` in tracefs and records appearing during UIC events or clock-scaling changes.
