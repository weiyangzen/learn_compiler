# Research: sources/linux/drivers/hwtracing/coresight/coresight-syscfg-configfs.h

## Purpose
Declares the configfs-facing containers and entry points for the CoreSight system-configuration manager. It is the narrow interface between manager logic and configfs object creation/removal.

## Important APIs/data structures
Defines `CSCFG_FS_SUBSYS_NAME` as `cs-syscfg`. `struct cscfg_fs_config` tracks a configuration descriptor, configfs group, active flag, and selected preset. `struct cscfg_fs_feature` wraps a feature descriptor. `struct cscfg_fs_param` identifies one parameter index within a feature. `struct cscfg_fs_preset` identifies one preset for one configuration.

## Control flow
The header has no executable control flow. `coresight-syscfg.c` calls the declared init, release, add, and delete functions; `coresight-syscfg-configfs.c` fills the containers and uses their embedded `config_group` objects as configfs items.

## Dependencies
Depends on Linux configfs declarations and `coresight-syscfg.h`, which provides the manager and descriptor API.

## Integration points
Included by both the syscfg manager and configfs implementation. It lets loaded configuration and feature descriptors be mirrored into configfs while preserving direct links back to the descriptor objects.

## Risks
The configfs containers hold raw descriptor pointers, so descriptors must outlive their registered configfs groups. The active and preset fields mirror manager state for sysfs-controlled activation and must be kept synchronized by store callbacks.

## Test/build signals
Compile coverage comes from syscfg builds. Runtime validation is indirect through successful configfs subsystem creation and add/remove operations for loaded configurations and features.
