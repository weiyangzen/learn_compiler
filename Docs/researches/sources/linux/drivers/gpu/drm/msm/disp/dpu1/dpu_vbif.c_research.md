# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_vbif.c

## Purpose
`dpu_vbif.c` programs DPU VBIF bus-interface policy: outstanding transaction limits, QoS remapping, memory types, error clearing, and debugfs exposure.

## Important APIs/Data Structures
The public functions are `dpu_vbif_set_ot_limit()`, `dpu_vbif_set_qos_remap()`, `dpu_vbif_clear_errors()`, `dpu_vbif_init_memtypes()`, and `dpu_debugfs_vbif_init()`. The main input structures are `struct dpu_vbif_set_ot_params`, `struct dpu_vbif_set_qos_params`, and the catalog-backed `struct dpu_hw_vbif` capabilities/ops.

## Control Flow
`dpu_vbif_set_ot_limit()` selects the KMS VBIF, optionally enables write gather, computes the desired OT limit from defaults and dynamic WFD pixels-per-second tables, skips programming if the value is unchanged, writes the new limit, halts the XIN, waits for halt acknowledgment, traces timeout failure, and unhalts the client. QoS remap selects RT or NRT tables and writes each priority level. Error clearing delegates to VBIF ops and logs pending/source bits. Memtype init iterates catalog memtype entries.

## Dependencies
It depends on `dpu_vbif.h`, `dpu_hw_vbif.h`, `dpu_trace.h`, debugfs, delays, ktime, and DRM logging. Hardware access is abstracted entirely through `vbif->ops`.

## Integration Points
Plane/performance programming feeds OT and QoS params into this module. KMS initialization calls memtype setup and optional debugfs setup. Tracepoints connect OT programming and XIN halt failures to DPU tracing.

## Risks
`_dpu_vbif_get_ot_limit()` returns `-EINVAL` through a `u32`, so invalid input can become a masked nonzero OT value if not guarded by caller checks. OT changes block while waiting for halt, so bad halt timeouts can delay atomic paths. Dynamic OT applies only to WFD and relies on sorted, complete catalog tables. Debugfs casts const catalog fields for debugfs helpers.

## Test/Build Signals
Build requires `CONFIG_DEBUG_FS` conditional coverage for debugfs symbols. Runtime signals include no XIN halt timeout traces, expected `dpu_perf_set_ot` trace entries, correct QoS table programming on RT/NRT pipes, and no persistent VBIF pending/source error logs.
