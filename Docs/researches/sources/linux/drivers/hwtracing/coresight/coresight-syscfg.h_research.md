# Research: sources/linux/drivers/hwtracing/coresight/coresight-syscfg.h

## Purpose
Declares the CoreSight system-configuration manager API and manager-owned data structures. It defines how configuration sets are loaded, how CoreSight devices register for feature matching, and how active configurations are selected and applied.

## Important APIs/data structures
`enum cscfg_load_ops` tracks no operation, load, or unload. `struct cscfg_manager` owns the manager device, registered-device list, feature/config descriptor lists, load-order list, active count, configfs subsystem, sysfs active selection, and load state. `struct cscfg_registered_csdev` records each participating CoreSight device, and `struct cscfg_load_owner_info` identifies preload or module-owned descriptor sets.

## Control flow
Callers initialize the manager with `cscfg_init()`, load descriptor arrays with `cscfg_load_config_sets()`, register devices with `cscfg_register_csdev()`, activate configurations by hash, and ask per-device enable/disable helpers to program active configurations around hardware enable/disable. `cscfg_exit()` unwinds the subsystem.

## Dependencies
Depends on configfs, public CoreSight device types, Linux device objects, and `coresight-config.h` descriptor types and per-device feature operations.

## Integration points
Included by the syscfg manager implementation, configfs facade, and CoreSight drivers that support complex configuration loading. It also exposes `cscfg_config_sysfs_get_active_cfg()` for sysfs-driven trace paths to discover the active configuration and preset.

## Risks
The API relies on stable descriptor ownership and reverse-order unload to preserve dependencies between later configurations and earlier features. The global active count prevents mutation during use, so callers must pair activation/deactivation and per-device enable/disable correctly.

## Test/build signals
Compile coverage comes from syscfg and configfs sources plus any driver that registers feature operations. Runtime validation is successful manager initialization, descriptor load/unload, device registration, and active configuration programming.
