# Research: sources/linux/drivers/hwtracing/coresight/coresight-config.c

## Purpose
This file implements generic CoreSight configuration programming helpers. It copies feature/config descriptor values into per-device driver register storage, handles parameter substitution and presets, and saves selected register values when configurations are disabled.

## Important APIs and Data Structures
- `cscfg_set_reg()` writes descriptor values into device-driver storage, including 64-bit and masked 32-bit writes.
- `cscfg_save_reg()` copies back driver storage into descriptors marked `CS_CFG_REG_TYPE_VAL_SAVE`.
- `cscfg_init_reg_param()` binds a parameter instance to the register it controls.
- `cscfg_reset_feat()` restores a loaded feature to descriptor defaults.
- `cscfg_csdev_enable_config()` selects preset or current parameter values and programs all features.
- `cscfg_csdev_disable_config()` saves configured feature state on disable.

## Control Flow
Loaded features are reset by copying default parameter values and initializing each register descriptor. On enable, the config path either applies a selected preset across features in descriptor order or uses each parameter's current value. Then `cscfg_prog_config()` iterates the config's feature instances and calls `cscfg_set_on_enable()`, which writes into driver register storage under the driver's raw spinlock. On disable, `cscfg_save_on_disable()` saves only registers marked for preservation.

## Dependencies
This file depends on `coresight-config.h` for descriptor and instance structures, `coresight-priv.h` for CoreSight device context, Linux sysfs headers, raw spinlocks supplied by device drivers, and the syscfg loader that constructs valid `cscfg_feature_csdev` and `cscfg_config_csdev` instances.

## Integration Points
Device drivers use `cscfg_csdev_feat_ops` to load feature instances and pass pointers to their internal register storage. Syscfg selection paths call the exported enable/disable helpers while higher-level CoreSight paths control device activation. ETMv4 descriptor files rely on these helpers for parameterized register programming.

## Risks
Preset ordering is positional across all feature parameters, so descriptor order mistakes silently program wrong values. `cscfg_init_reg_param()` assumes load-time validation of parameter indexes. Masked writes operate on driver storage, not hardware registers directly, so driver synchronization with hardware remains the driver's responsibility. Raw spinlocks make caller context important.

## Test and Build Signals
Build coverage requires CoreSight config support. Runtime validation includes loading preloaded configs, changing parameters through syscfg interfaces, enabling configs with preset 0 and nonzero presets, and confirming the target driver register storage changes as expected before hardware programming.
