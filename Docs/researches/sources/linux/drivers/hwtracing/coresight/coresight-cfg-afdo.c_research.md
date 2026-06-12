# Research: sources/linux/drivers/hwtracing/coresight/coresight-cfg-afdo.c

## Purpose
This file declares the preloaded ETMv4 "strobing" feature and the "autofdo" CoreSight system configuration that uses it. The configuration provides preset parameter sets for periodic trace windows intended for AutoFDO-style sampling.

## Important APIs and Data Structures
- `strobe_params` defines `window` and `period` parameters with default values.
- `strobe_regs` describes ETMv4 resource selectors, counters, sequencer registers, and masked `TRCVICTLR` programming.
- `struct cscfg_feature_desc strobe_etm4x` exports the feature descriptor for ETMv4 sources.
- `afdo_ref_names` links the `autofdo` configuration to the `strobing` feature.
- `afdo_presets` supplies nine parameter sets with a fixed window and varying period ratio.
- `struct cscfg_config_desc afdo_etm4x` exports the selectable system configuration.

## Control Flow
There is no executable function flow. At build time, ETMv4-specific descriptors are compiled when `CONFIG_CORESIGHT_SOURCE_ETM4X` is enabled. During CoreSight syscfg preload, `coresight-cfg-preload.c` passes these descriptors to `cscfg_load_config_sets()`, which later maps feature register descriptors into ETMv4 driver storage.

## Dependencies
The descriptors depend on `coresight-config.h` for generic syscfg structures and on `coresight-etm4x-cfg.h` for ETMv4 register offsets and resource-class identifiers.

## Integration Points
`strobe_etm4x` and `afdo_etm4x` are declared in `coresight-cfg-preload.h`, referenced by preload arrays, and consumed by the CoreSight syscfg subsystem. The feature targets devices matching `CS_CFG_MATCH_CLASS_SRC_ETM4`, so ETMv4 source drivers must implement compatible config loading.

## Risks
Preset shape must match `nr_total_params`; any mismatch would program the wrong parameter into the wrong register. Resource descriptors reserve ETM selectors, counters, and sequencer resources, so conflicts with other ETMv4 features must be caught by the loader. The `period` description and presets encode ratios, while the underlying parameter values are direct register values; users may misinterpret the units.

## Test and Build Signals
Build signal is gated by `CONFIG_CORESIGHT_SOURCE_ETM4X`. Runtime signals include presence of the `autofdo` config and `strobing` feature in syscfg/configfs, successful activation on ETMv4 sources, and trace output showing periodic capture behavior with each preset.
