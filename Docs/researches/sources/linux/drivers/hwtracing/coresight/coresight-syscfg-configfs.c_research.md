# Research: sources/linux/drivers/hwtracing/coresight/coresight-syscfg-configfs.c

## Purpose
Exposes the CoreSight system-configuration manager through configfs. It creates the `cs-syscfg` subsystem with `configurations` and `features` groups, read-only descriptor views, writable activation and preset controls, and writable feature parameter values.

## Important APIs/data structures
Uses `struct cscfg_fs_config`, `struct cscfg_fs_feature`, `struct cscfg_fs_param`, and `struct cscfg_fs_preset` from the companion header. Public functions are `cscfg_configfs_init()`, `cscfg_configfs_release()`, `cscfg_configfs_add_config()`, `cscfg_configfs_add_feature()`, `cscfg_configfs_del_config()`, and `cscfg_configfs_del_feature()`.

## Control flow
Initialization creates a configfs subsystem named `cs-syscfg`, adds default `configurations` and `features` groups, and registers the subsystem. Adding a configuration creates a group with description, feature references, enable, preset, and per-preset subgroups. Adding a feature creates a group with description, match flags, parameter count, and optional `params/<name>/value` subgroups. Writes to `enable`, `preset`, or parameter `value` delegate state changes to the syscfg manager.

## Dependencies
Depends on configfs, `coresight-config.h` descriptors, the syscfg manager APIs in `coresight-syscfg.h`, device-managed allocation from `cscfg_device()`, and the kernel string parsing helpers.

## Integration points
Called by `coresight-syscfg.c` during manager initialization and during load/unload of configuration sets. It is the user-visible control plane for activating sysfs-controlled CoreSight configurations and tuning feature parameters.

## Risks
Configfs callbacks run under configfs locking, so the syscfg manager deliberately performs configfs registration and unregistration outside its list mutex. Parameter value updates are rejected by the manager when any configuration is active. Presets are one-based and validated against the descriptor count.

## Test/build signals
Build success requires configfs and syscfg descriptors. Runtime signals include `/config/cs-syscfg/configurations`, `/config/cs-syscfg/features`, correct descriptor files, successful enable/preset writes, and clean group removal on unload.
