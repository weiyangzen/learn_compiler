# Research: sources/linux/drivers/gpu/drm/xe/xe_configfs.h

## Purpose
`xe_configfs.h` exposes Xe configfs initialization and per-PCI-device configuration query helpers. It also provides no-op/default fallbacks when configfs is disabled.

## Important APIs/Data Structures
- `xe_configfs_init()` and `xe_configfs_exit()` register/unregister the `xe` configfs subsystem.
- Query helpers expose survivability mode, allowed GTs, allowed engines, PSMI enablement, context-restore batch buffers, SR-IOV max VFs, and admin-only PF mode.
- Disabled-configfs inline fallbacks return defaults from `xe_defaults.h` and module parameters.

## Control Flow
At module init, configfs is registered if enabled. During PCI probe, callers query attributes for the target `pci_dev`; if no matching configfs group exists, default values are returned. Writes are expected before the device binds.

## Dependencies
The header depends on Linux configfs Kconfig state, PCI device identity, Xe engine classes, module parameters, and default constants.

## Integration Points
`xe_configfs.c` implements the enabled path. Probe code uses these helpers to customize GT/engine availability, survivability behavior, PSMI, SR-IOV policy, and injected context restore batches.

## Risks
Fallbacks must match enabled-path defaults or behavior diverges by build configuration. SR-IOV helpers are only present under `CONFIG_PCI_IOV`, so callers must guard them consistently.

## Test/Build Signals
Build matrix should cover `CONFIG_CONFIGFS_FS` on/off and `CONFIG_PCI_IOV` on/off. Runtime tests should create configfs groups before binding and verify query helpers observe those values.
