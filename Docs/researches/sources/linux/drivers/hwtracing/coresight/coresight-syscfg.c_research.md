# Research: sources/linux/drivers/hwtracing/coresight/coresight-syscfg.c

## Purpose
Implements the CoreSight system-configuration manager. It loads feature and configuration descriptors, matches them to registered CoreSight devices, exposes them through configfs and perf symlinks, tracks activation, and programs active configurations into devices.

## Important APIs/data structures
Central state is the singleton `struct cscfg_manager`, protected by `cscfg_mutex`. Public APIs include `cscfg_load_config_sets()`, `cscfg_unload_config_sets()`, `cscfg_register_csdev()`, `cscfg_unregister_csdev()`, `cscfg_activate_config()`, `cscfg_deactivate_config()`, `cscfg_csdev_enable_active_config()`, and `cscfg_csdev_disable_active_config()`. Per-device instances use `struct cscfg_feature_csdev` and `struct cscfg_config_csdev`.

## Control flow
Initialization creates the manager device, registers configfs, and preloads built-in configurations. Loading adds features first, validates configuration feature references, adds matching feature/config instances to registered devices, creates perf symlinks, records load ownership, then publishes configfs groups. Activation finds a configuration by event hash, checks availability, increments descriptor and global active counts, and pins module owners when needed. Device enable finds a matching active config, programs it through generic config helpers, and records the active context until disable saves/restores state and drops references.

## Dependencies
Depends on `coresight-config.h` descriptor and programming helpers, `coresight-etm-perf.h` perf filesystem integration, configfs support from `coresight-syscfg-configfs.c`, module reference counting, lists, atomics, spinlocks, and the CoreSight device model.

## Integration points
CoreSight source drivers register with match flags and feature load operations. Perf selects configurations by event hash through the ETM perf integration, while configfs can activate one sysfs-controlled configuration and preset. The manager bridges descriptor-level configuration to per-device hardware programming.

## Risks
Load/unload ordering is strict: only the most recently loaded owner can unload, and active configurations block unload or parameter changes. Configfs manipulation must occur outside the manager mutex to avoid lock ordering problems. Partial load failures require cleanup across descriptor lists, device lists, perf symlinks, and configfs groups. Active contexts are protected by per-device spinlocks but can race with disable paths, so enable rechecks the pointer before marking enabled.

## Test/build signals
Build success requires syscfg, configfs, and config descriptor helpers. Runtime signals include `cs_system_cfg` device creation, `cs-syscfg` configfs population, preloaded configuration availability, successful source-device registration, successful perf/sysfs activation, and clean unload during `cscfg_exit()`.
