# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm4x-cfg.c

## Purpose
This file connects ETMv4 CoreSight devices to the generic CoreSight system configuration framework. It validates feature register offsets and maps each allowed register description to a pointer inside the ETMv4 driver's shadow `struct etmv4_config`, allowing configfs or perf-selected configurations to program ETMv4 trace settings safely.

## Important APIs/Data Structures
`etm4_cfg_map_reg_offset()` is the key mapper. It receives an ETMv4 device, a `struct cscfg_regval_csdev`, and a register offset, then sets `reg_csdev->driver_regval` to the matching field in `drvdata->config`.

The `CHECKREG` and `CHECKREGIDX` helper macros map fixed or indexed offsets to scalar or array fields.

`etm4_cfg_load_feature()` is the per-device feature loader. It sets `feat_csdev->drv_spinlock` to the ETMv4 driver lock and maps all feature register descriptions.

`etm4_cscfg_register()` registers the CoreSight device with match flags `CS_CFG_MATCH_CLASS_SRC_ALL` and `CS_CFG_MATCH_CLASS_SRC_ETM4`.

## Control Flow
When an ETMv4 device registers with the configuration framework, `etm4_cscfg_register()` supplies `etm4_cfg_load_feature()` as the load operation.

For each feature loaded onto a device, `etm4_cfg_load_feature()` retrieves `struct etmv4_drvdata`, points generic programming at the ETMv4 spinlock, and iterates feature register descriptors. Each descriptor offset is passed to `etm4_cfg_map_reg_offset()`.

The mapper accepts only trace-capture programming registers: event controls, stall/timestamp/sync/cycle controls, ViewInst controls, sequencer, external input, context/VMID masks, indexed sequencer controls, single-shot controls/status/PE compare, context/VMID values, resource selectors, address comparators, and counters. Unknown or intentionally reserved offsets return `-EINVAL`, causing feature load failure.

## Dependencies
This file depends on `coresight-etm4x.h` for ETMv4 register offsets and `struct etmv4_config`, on `coresight-config.h` and `coresight-syscfg.h` for the configuration framework contracts, and on CoreSight private helpers.

## Integration Points
`coresight-etm4x-core.c` calls `etm4_cscfg_register()` after registering each ETMv4 CoreSight source. Perf event parsing can activate a configuration by hash, and sysfs/configfs can enable active configurations; both routes rely on this file's register-to-shadow mapping.

## Risks
The mapper is the safety boundary for generic configurations. Allowing offsets for driver-owned registers such as trace ID, programming control, claim, power, or management registers would let external configurations break source ownership or hardware sequencing.

Index calculations depend on ETMv4 register spacing. A wrong mask or divisor maps feature writes into the wrong shadow array element.

Status registers such as single-shot status are mappable because the driver uses them as part of restart behavior. Feature authors must understand which fields are writable or read/modify/write meaningful.

## Test/Build Signals
Build signals include successful references to ETMv4 register macros and cscfg structures. Runtime signals include successful `cscfg_register_csdev()` for ETMv4 devices, feature load rejection for unsupported offsets, and correct programming of active configs during sysfs or perf enable without touching forbidden registers.

