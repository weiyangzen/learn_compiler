# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm.h

## Purpose
This header defines ETMv3/PTM register offsets, bit masks, mode flags, default event encodings, the ETMv3 configuration state, and the ETMv3 driver-private state. It is the shared interface between the ETMv3 core driver and its sysfs support.

## Important APIs/Data Structures
The register map covers trace registers such as `ETMCR`, `ETMCCR`, `ETMTRIGGER`, `ETMSR`, `ETMTEEVR`, `ETMTECR1`, address comparator registers, counters, sequencer registers, context ID comparators, sync/timestamp registers, `ETMTRACEIDR`, and management registers such as `ETMOSLAR`, `ETMOSLSR`, `ETMPDCR`, and `ETMPDSR`.

Mode flags include `ETM_MODE_EXCLUDE`, `ETM_MODE_CYCACC`, `ETM_MODE_STALL`, `ETM_MODE_TIMESTAMP`, `ETM_MODE_CTXID`, `ETM_MODE_BBROAD`, `ETM_MODE_RET_STACK`, and the shared exclude-kernel/user bits included in `ETM_MODE_ALL`.

`struct etm_config` is the software shadow of ETMv3 programming state. It holds control, trigger, enable, address comparator, counter, sequencer, context ID, sync, and timestamp event values.

`struct etm_drvdata` is per-device state. It stores CoreSight access information, clocks, the registered `coresight_device`, locking, CPU affinity, architectural capability fields, trace ID, and the active `struct etm_config`.

The inline `etm_writel()` and `etm_readl()` abstract register access through either CP14 or memory-mapped IO.

Exported declarations include `coresight_etm_groups`, `etm_set_default()`, `etm_config_trace_mode()`, `get_etm_config()`, and `etm_release_trace_id()`.

## Control Flow
The header enables the ETMv3 core driver to probe hardware capabilities, seed `struct etm_config`, program the register file, and expose sysfs attributes over the same state. Register access goes through `etm_readl()`/`etm_writel()`, which select CP14 or MMIO based on `drvdata->use_cp14`.

## Dependencies
The file depends on Linux spinlocks, local counters, CoreSight private helpers, and architecture-specific CP14 ETM access helpers referenced by the inline functions. It also depends on shared CoreSight trace ID and mode definitions.

## Integration Points
`coresight-etm3x-core.c` owns device probing, enable/disable, CPU hotplug, power management, and perf/sysfs mode selection using this header. `coresight-etm3x-sysfs.c` exposes and mutates `struct etm_config` through sysfs using the masks and register names defined here.

## Risks
The CP14 and MMIO paths must remain behaviorally equivalent. Missing barriers around CP14 accesses can cause stale or incomplete programming.

`ETM_MAX_ADDR_CMP` is 16 while perf uses `ETM_ADDR_CMP_MAX` of 8. Code must be clear whether it is counting single comparators or comparator pairs.

Sysfs writes directly alter shadow register state. Incorrect masks or missing locking can produce unsupported hardware programming during the next enable.

## Test/Build Signals
Build signals include successful compilation of both ETMv3 core and sysfs objects against the exported symbols. Runtime signals include readable management sysfs registers, correct CPU-specific device registration, successful trace ID allocation, and correct behavior when the platform uses CP14 access instead of MMIO.

