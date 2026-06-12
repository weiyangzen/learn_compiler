# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm-perf.h

## Purpose
This header defines the perf-facing contract shared by CoreSight ETM source drivers, sink drivers, and configuration code. It declares perf config bit-field positions, address-filter containers, event AUX metadata, sink/config symlink helpers, and PMU lifecycle entry points.

## Important APIs/Data Structures
`ETM_ADDR_CMP_MAX` is set to 8 for perf address filters. The comment explains that ETMv3 and ETMv4 both implement at most eight address comparators for this perf use case, with actual availability validated later by source drivers.

The `ATTR_CFG_FLD_*` macros describe perf attribute fields for `preset`, `timestamp`, `branch_broadcast`, `cycacc`, `contextid1`, `contextid2`, deprecated timestamp, `retstack`, `sinkid`, `configid`, and `cc_threshold`. These are consumed through `ATTR_CFG_GET_FLD()` and generated as PMU format files by `coresight-etm-perf.c`.

`struct etm_filter` represents one filter, with `start_addr`, `stop_addr`, and an `enum etm_addr_type` describing range, start, or stop semantics.

`struct etm_filters` stores up to `ETM_ADDR_CMP_MAX` filters plus `nr_filters` and `ssstatus`, the latter preserving ETMv4 start/stop state across perf scheduling.

`struct etm_event_data` is the per-perf-session object. It owns deferred cleanup work, the accepted CPU mask, the set of CPUs that have emitted AUX hardware IDs, sink buffer configuration, active CoreSight config hash, and a per-CPU path array.

`etm_perf_sink_config()` is an inline helper for sink drivers to recover `snk_config` from a `perf_output_handle`.

## Control Flow
The header itself has no runtime control flow, but its structures define the flow between PMU setup, source enablement, and sink buffer management. Perf allocates `struct etm_event_data` during AUX setup, source drivers consume `struct etm_filters` during event parsing, and sink drivers recover `snk_config` during buffer updates.

## Dependencies
It depends on percpu definitions, `coresight-priv.h`, forward declarations for `struct coresight_device` and `struct cscfg_config_desc`, perf AUX handles, and the shared `enum etm_addr_type` from CoreSight private definitions.

## Integration Points
ETMv3 and ETMv4 source drivers include this header for perf config parsing and trace-ID release behavior. Sink drivers use `etm_perf_sink_config()` and the sink symlink helpers to integrate their buffers with the ETM PMU. CoreSight system configuration code uses the cscfg symlink helpers to expose selectable perf events.

## Risks
The bit-field macros form a user ABI through PMU `format` files. Moving or reusing fields can break existing perf command lines and tooling.

`ETM_ADDR_CMP_MAX` is a generic ceiling, not proof that a particular CPU has enough comparators. Source drivers must still reject filters that cannot be mapped.

The deprecated timestamp field remains recognized for compatibility. Removing it without compatibility handling would break older users.

## Test/Build Signals
Compile checks should ensure all declared helpers are defined by `coresight-etm-perf.c` and all `ATTR_CFG_FLD_*` names used by source drivers are present here. Runtime validation is visible through PMU format files matching these field names and through successful sink/config selection using `sinkid` and `configid`.

