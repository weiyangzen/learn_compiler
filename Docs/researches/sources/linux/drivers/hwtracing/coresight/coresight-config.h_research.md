# Research: sources/linux/drivers/hwtracing/coresight/coresight-config.h

## Purpose
This header defines the generic data model for CoreSight system configurations and device features. It provides descriptor structures for static/dynamic configuration definitions and instance structures for configurations loaded into concrete CoreSight devices.

## Important APIs and Data Structures
- Register descriptor flags classify standard/resource registers, parameter-driven values, masks, 64-bit values, and save-on-disable behavior.
- Match flags select compatible device classes, currently generic sources and ETMv4 sources.
- `struct cscfg_parameter_desc`, `struct cscfg_regval_desc`, `struct cscfg_feature_desc`, and `struct cscfg_config_desc` describe reusable definitions.
- `struct cscfg_regval_csdev`, `struct cscfg_parameter_csdev`, `struct cscfg_feature_csdev`, and `struct cscfg_config_csdev` represent per-device loaded instances.
- `struct cscfg_csdev_feat_ops` defines driver hooks for loading features.
- Prototypes expose config enable/disable and feature reset helpers.

## Control Flow
The header does not execute logic. It defines how syscfg loaders, feature descriptors, and CoreSight device drivers exchange configuration data. Descriptor definitions are loaded first; matching device drivers then instantiate feature data and provide driver storage pointers; enable/disable helpers consume those instances.

## Dependencies
It depends on Linux CoreSight public types, integer types, lists, configfs groups, atomics, raw spinlocks, and device structures supplied by other headers included in compilation units.

## Integration Points
Preload descriptor files create `cscfg_feature_desc` and `cscfg_config_desc` objects. `coresight-config.c` implements the declared helpers. Device-specific drivers, especially ETMv4 code, consume `cscfg_feature_csdev` instances to map generic register descriptors to hardware-specific configuration fields.

## Risks
Bitfield widths in `cscfg_regval_desc` constrain register offset and hardware-info values; larger future register maps would need schema changes. Flexible-array use in `cscfg_config_csdev` requires correct allocation sizing. Descriptor data is pointer-heavy and often static, so ownership and unload handling must be explicit.

## Test and Build Signals
Compile-time signals include descriptor initializers type-checking against this schema. Runtime signals include successful feature matching, config activation, preset validation, configfs/sysfs visibility, and absence of parameter or register index validation failures from the loader.
