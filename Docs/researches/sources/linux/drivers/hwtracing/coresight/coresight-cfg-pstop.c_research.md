# Research: sources/linux/drivers/hwtracing/coresight/coresight-cfg-pstop.c

## Purpose
This file declares the preloaded ETMv4 "gen_etrig" feature and "panicstop" configuration. The feature programs ETM resources to generate an external trigger when execution matches a kernel address, defaulting to the `panic` symbol.

## Important APIs and Data Structures
- `gen_etrig_params` contains one `address` parameter initialized to `(u64)panic`.
- `gen_etrig_regs` describes ETMv4 selector, address comparator, address comparator type, and event-control register programming.
- `struct cscfg_feature_desc gen_etrig_etm4x` exports the feature descriptor.
- `pstop_ref_names` links the `panicstop` configuration to `gen_etrig`.
- `struct cscfg_config_desc pstop_etm4x` exports the configuration descriptor.

## Control Flow
The file contributes static descriptors only. During preload, syscfg loads `gen_etrig_etm4x` and `pstop_etm4x`; later activation on ETMv4 devices copies the `address` parameter into the 64-bit address comparator register descriptor and programs the ETM driver state.

## Dependencies
It depends on `coresight-config.h` for generic descriptor types and `coresight-etm4x-cfg.h` for ETMv4 register offsets/resource metadata. It also depends on the kernel `panic` symbol being available for the default parameter value.

## Integration Points
The feature matches ETMv4 source devices through `CS_CFG_MATCH_CLASS_SRC_ETM4`. `coresight-cfg-preload.c` references the exported descriptors, and `coresight-config.c` handles parameter-to-register assignment when the config is enabled.

## Risks
Using a function address as a default parameter couples this config to kernel symbol layout and address width. Comparator and event-control values are hardware-specific and can conflict with other ETM resource users. The configuration supplies no presets, so users rely on the default or manually edited parameter values.

## Test and Build Signals
Build requires ETMv4 config support. Runtime signals include the `panicstop` config being visible, activation succeeding on ETMv4 sources, and ETM programming showing an external trigger generated on the configured address comparator event.
