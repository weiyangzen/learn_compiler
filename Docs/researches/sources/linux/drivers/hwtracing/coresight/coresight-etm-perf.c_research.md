# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm-perf.c

## Purpose
This file implements the CoreSight ETM perf PMU glue. It registers the `cs_etm` PMU, exposes perf format attributes, builds per-CPU CoreSight source-to-sink paths for AUX tracing, allocates sink buffers, starts and stops ETM trace sources during perf scheduling, and publishes sysfs selector entries for sinks and CoreSight system configurations.

## Important APIs/Data Structures
The central PMU object is the static `etm_pmu`, registered by `etm_perf_init()` and unregistered by `etm_perf_exit()`. `etm_perf_up` gates symlink creation until the PMU is live.

`struct etm_ctxt` is per-CPU runtime state containing the active `perf_output_handle` and a stable `struct etm_event_data *`. Keeping `event_data` outside the handle is important because sink IRQ paths can end and clear the perf AUX handle before ETM teardown needs the path data.

`DEFINE_PER_CPU(struct coresight_device *, csdev_src)` maps CPU numbers to their ETM source device. ETMv3 and ETMv4 source drivers populate it through `etm_perf_symlink()`.

The PMU callbacks include `etm_event_init()`, `etm_setup_aux()`, `etm_free_aux()`, `etm_event_start()`, `etm_event_stop()`, `etm_event_add()`, `etm_event_del()`, `etm_addr_filters_validate()`, and `etm_addr_filters_sync()`.

Sysfs integration APIs include `etm_perf_symlink()`, `etm_perf_add_symlink_sink()`, `etm_perf_del_symlink_sink()`, `etm_perf_add_symlink_cscfg()`, and `etm_perf_del_symlink_cscfg()`.

## Control Flow
Initialization fills `etm_pmu` with AUX tracing callbacks, address-filter callbacks, format groups, and capabilities including `PERF_PMU_CAP_EXCLUSIVE`, `PERF_PMU_CAP_ITRACE`, and `PERF_PMU_CAP_AUX_PAUSE`, then calls `perf_pmu_register()`.

During event open, `etm_event_init()` accepts only events with the ETM PMU type and allocates `event->hw.addr_filters`. If the event is a child, it copies the parent's filters.

During AUX setup, `etm_setup_aux()` allocates `struct etm_event_data`, resolves an optional user-selected sink from the `sinkid` perf config field, optionally activates a CoreSight configuration from `configid`, then iterates the event CPU mask. For each usable CPU, it finds the ETM source, checks AUX pause support, selects a compatible sink, builds a CoreSight path, assigns a trace ID, starts perf trace-ID accounting, and stores the path in the per-CPU path array. It then allocates one sink buffer configuration through the selected sink's `alloc_buffer()`.

When perf schedules the event in, `etm_event_start()` begins AUX output, verifies the current CPU was accepted by setup, enables the CoreSight path, enables the source driver in `CS_MODE_PERF`, and emits the CPU/trace-ID/sink-ID AUX hardware ID once per CPU. Resume mode calls `coresight_resume_source()`.

When perf schedules out or stops, `etm_event_stop()` can either pause via `etm_event_pause()` or disable the source, update the sink buffer, end AUX output, and disable the path. `etm_free_aux()` defers cleanup to `free_event_data()` because freeing paths, sink buffers, and config state may not be safe in IRQ context.

## Dependencies
This file depends on the Linux perf AUX interface, CoreSight path and sink APIs, CoreSight trace-ID allocation, CoreSight system configuration activation, CPU masks, percpu storage, workqueues, and string hashing. It includes `coresight-etm-perf.h`, `coresight-config.h`, `coresight-priv.h`, `coresight-syscfg.h`, and `coresight-trace-id.h`.

## Integration Points
ETMv3 and ETMv4 source drivers call `etm_perf_symlink()` after registering their CoreSight source, which creates `/sys/bus/event_source/devices/cs_etm/cpuN` links and populates `csdev_src`.

Sink drivers call the sink symlink helpers to publish sink names under the PMU `sinks` group. CoreSight configuration code calls the cscfg helpers to publish selectable events under the PMU `events` group.

The source-driver contract is `source_ops(csdev)->enable()`, `disable()`, `pause_perf()`, and `resume_perf()`. The sink-driver contract is `alloc_buffer()`, `free_buffer()`, and `update_buffer()`.

## Risks
Path setup must reject CPUs without a source, without a compatible sink, without pause/resume support when `aux_start_paused` is requested, or without a valid trace ID. Incorrect mask handling would make perf silently trace on unsupported CPUs or fail late.

Perf AUX handle lifetime is fragile. The file explicitly keeps `event_data` in per-CPU context to survive sink-side handle truncation, and stop paths repeatedly check `handle->event` before updating or ending output.

Address filtering intentionally rejects more than eight filters and rejects mixed range plus start/stop filter sessions. This policy must stay aligned with ETMv3 and ETMv4 filter programming limits.

The source contains duplicated comment terminators in the viewed snippets around event start and address-filter validation. If present in the actual compile unit, these are build hazards.

## Test/Build Signals
Build coverage should include `CONFIG_CORESIGHT`, `CONFIG_CORESIGHT_SOURCE_ETM3X`, and `CONFIG_CORESIGHT_SOURCE_ETM4X` combinations, because format attributes and source callbacks differ by ETM generation.

Runtime signals include successful `perf_pmu_register()` for `CORESIGHT_ETM_PMU_NAME`, presence of PMU `format`, `sinks`, and `events` groups, creation/removal of `cpuN` symlinks, successful AUX buffer allocation, emitted `perf_report_aux_output_id()` records, and clean teardown through deferred `free_event_data()`.

