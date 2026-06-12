# Research: sources/linux/drivers/gpu/drm/xe/xe_module.h

## Purpose
`xe_module.h` declares module-wide Xe configuration parameters and the global `xe_modparam` instance.

## Important APIs/Data Structures
`struct xe_modparam` contains flags and values for execlist forcing, display probing, VRAM BAR sizing, GuC logging, GuC/HuC/GSC firmware path overrides, force-probe strings, optional `max_vfs`, wedged-mode policy, and SVM notifier size. `extern struct xe_modparam xe_modparam` exposes the global settings.

## Control Flow
The header has no executable flow. Module parameter registration in `xe_module.c` writes into this structure, and the rest of the driver reads it during probe and runtime policy decisions.

## Dependencies
It includes `<linux/types.h>` and conditionally exposes SR-IOV configuration under `CONFIG_PCI_IOV`.

## Integration Points
Probe, firmware loading, display setup, SR-IOV provisioning, wedged behavior, and SVM notification sizing can all consume fields from `xe_modparam`.

## Risks
Because this is global module state, changes affect all devices managed by the module. Unsafe parameter declarations in the C file mean some values may bypass normal safety expectations.

## Test/Build Signals
Compile coverage should include `CONFIG_PCI_IOV` to verify the conditional field layout. Runtime signals are module parameter parsing and downstream behavior during probe.
