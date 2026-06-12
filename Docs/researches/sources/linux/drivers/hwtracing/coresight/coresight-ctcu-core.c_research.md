# Research: sources/linux/drivers/hwtracing/coresight/coresight-ctcu-core.c

## Purpose
This file implements the Qualcomm CoreSight TMC Control Unit helper driver. CTCU programs ATID filter bits for connected ETR sinks so trace data is filtered by source trace ID for each ETR port.

## Important APIs and Data Structures
- `CTCU_ATID_REG_OFFSET()` and `CTCU_ATID_REG_BIT()` map trace IDs to ATID register offsets and bits.
- `sa8775p_etr_cfgs` and `sa8775p_cfgs` provide SoC-specific ETR ATID offsets.
- `ctcu_program_atid_register()` updates one ATID register under CoreSight unlock/lock.
- `__ctcu_set_etr_traceid()` handles per-port/per-trace-ID refcounting and register updates.
- `ctcu_enable()` and `ctcu_disable()` are CoreSight helper operations.
- `ctcu_probe()` creates the helper device with subtype `CORESIGHT_DEV_SUBTYPE_HELPER_CTCU`.

## Control Flow
Platform probe enables runtime PM, maps MMIO, gets clocks, loads match-data ATID offsets, initializes the spinlock, and registers a CoreSight helper. During path enable, CoreSight calls `ctcu_enable()`, which gets the sink from the path, validates the path trace ID, finds the active CTCU input port connected to that sink, and sets the trace ID bit. Disable mirrors this by decrementing the refcount and clearing the bit only when the last user releases it.

## Dependencies
The driver depends on the CoreSight helper framework, platform device APIs, OF match data, PM runtime, clocks, raw MMIO access, `coresight-trace-id.h`, and `coresight_get_sink()` from the core path layer.

## Integration Points
CTCU is modeled as a CoreSight helper adjacent to ETR sinks, so `coresight-core.c` enables it before trace capture and disables it after. It uses `path->trace_id`, which is assigned by the core trace ID path, and sink connection data from CoreSight platform data to determine the ETR port.

## Risks
Trace ID refcounts are `u8`, so pathological sharing could wrap if many sessions reuse the same trace ID and port. Register range validation compares derived offsets against a fixed ATID block size, so SoC data must be accurate. The helper requires a valid path sink and trace ID; missing trace ID assignment makes enable fail. Raw register access relies on correct CoreSight lock handling.

## Test and Build Signals
Build coverage requires the platform driver and matching compatible, such as `qcom,sa8775p-ctcu`. Runtime signals include successful probe, CoreSight helper links to ETR sinks, valid trace ID debug logs during trace path enable, ATID bit changes for enable/disable, and correct filtering when multiple sources target ETRs.
