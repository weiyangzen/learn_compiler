# Research: sources/linux/drivers/gpu/drm/nouveau/nouveau_debugfs.h

## Purpose
Declares Nouveau debugfs state and init/fini hooks, with no-op fallbacks when debugfs is disabled.

## Important APIs/Data Structures
`struct nouveau_debugfs` contains the nvif control object used for pstate control. Inline `nouveau_debugfs(dev)` retrieves the per-device object. Public declarations include per-minor `nouveau_drm_debugfs_init`, per-device `nouveau_debugfs_init/fini`, module root `nouveau_module_debugfs_init/fini`, and `nouveau_debugfs_root`.

## Control Flow
When `CONFIG_DEBUG_FS` is enabled, callers create module and device debugfs state and register minor files. When disabled, all hooks compile to empty or success-returning inline stubs.

## Dependencies
Includes DRM debugfs declarations and Nouveau driver state only in the enabled branch.

## Integration Points
Used by `nouveau_drm.c` driver registration and device init/fini, and implemented by `nouveau_debugfs.c`.

## Risks
Code outside the enabled branch must tolerate `drm->debugfs` being absent. The conditional ABI means compile coverage should include both debugfs enabled and disabled builds.

## Test/Build Signals
Build with and without `CONFIG_DEBUG_FS`. Runtime with debugfs enabled should create per-module and per-minor entries and destroy them cleanly on module unload/device removal.
